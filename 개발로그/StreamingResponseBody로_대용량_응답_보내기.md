# Spring MVC — StreamingResponseBody로 대용량 응답 보내기

> DB에서는 500건씩 조회하고, HTTP 응답 하나의 본문에 이어 쓴다. 전체 결과를 담는 리스트가 필요 없다.

## 왜 DB 조회만 나누면 부족할까?

JVM을 `-Xmx1g`로 실행하는데 전체 결과의 **Java 객체가 힙에서 2GiB**를 차지한다면, 리스트를 채우다가 `OutOfMemoryError`가 날 수 있다. 이 크기는 JSON 파일 크기와 별개다.

- **한 번에 조회 후 `subList()`** → 나누는 시점에 이미 전부 조회했다.
- **500건씩 조회 후 `allRows.addAll(batch)`** → 조회는 나눴지만, 결국 전체 결과가 힙에 쌓인다.
- **500건씩 조회 후 응답에 바로 쓰기** → 이전 배치를 계속 참조할 필요가 없다. 참조가 끊긴 객체는 GC가 회수할 수 있다.

OOM을 잡아서 쪼개려는 시점에는 이미 객체 할당이 실패했다. 처음부터 전체 결과를 모으지 않는 흐름으로 설계한다.

## StreamingResponseBody가 하는 일

컨트롤러가 `StreamingResponseBody`를 반환하면 Spring MVC는 그 콜백을 비동기로 실행하고, **HTTP 응답에 연결된 `OutputStream`**을 넘긴다. 애플리케이션이 DB 조회 단위와 반복을 정하고, Jackson이 각 레코드를 JSON으로 바꿔 같은 스트림에 쓴다.

아래 그림에서 2,000건은 설명용이다. 마지막 빈 조회로 반복이 끝난다.

```mermaid
flowchart TD
    A["클라이언트가 GET 요청 1회"] --> B["Spring이 응답 OutputStream을 콜백에 전달"]
    B --> C["같은 응답 본문에 JSON 배열 열기"]
    C --> D["DB에서 마지막 ID 이후 최대 500건 조회"]
    D --> E{"조회 결과가 있는가?"}
    E -->|있음| F["같은 응답 본문에 배치 이어 쓰기"]
    F --> G["마지막 ID 갱신"]
    G --> D
    E -->|없음| H["JSON 배열 닫기 후 HTTP 응답 종료"]
```

**요청 1개, 응답 1개, JSON 배열 1개.** 서버는 배열 안의 레코드를 500건씩 네 차례 써 내려간다. 클라이언트가 데이터를 받는 시점이나 묶음 크기는 네트워크와 프록시 버퍼링에 따라 달라진다.

## 예제 — Spring MVC + JdbcTemplate + Jackson 2

`users.id`는 1 이상인 고유 키라고 가정한다. `LIMIT`을 지원하는 DB에서 실행하는 예제다.

```java
import com.fasterxml.jackson.core.JsonGenerator;
import com.fasterxml.jackson.databind.ObjectMapper;
import com.fasterxml.jackson.databind.SerializationFeature;
import org.springframework.http.MediaType;
import org.springframework.jdbc.core.JdbcTemplate;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;
import org.springframework.web.servlet.mvc.method.annotation.StreamingResponseBody;

@RestController
public class UserExportController {
    private static final int BATCH_SIZE = 500;

    private final JdbcTemplate jdbc;
    private final ObjectMapper mapper;

    public UserExportController(JdbcTemplate jdbc, ObjectMapper mapper) {
        this.jdbc = jdbc;
        this.mapper = mapper;
    }

    @GetMapping(value = "/users/export", produces = MediaType.APPLICATION_JSON_VALUE)
    public StreamingResponseBody exportUsers() {
        return out -> {
            var writer = mapper.writer().without(SerializationFeature.FLUSH_AFTER_WRITE_VALUE);
            try (var json = mapper.getFactory().createGenerator(out)) {
                json.disable(JsonGenerator.Feature.AUTO_CLOSE_TARGET);
                json.disable(JsonGenerator.Feature.AUTO_CLOSE_JSON_CONTENT);
                json.writeStartArray();

                long lastId = 0;
                while (true) {
                    var batch = jdbc.query("""
                            SELECT id, name
                            FROM users
                            WHERE id > ?
                            ORDER BY id
                            LIMIT ?
                            """,
                            (rs, rowNum) -> new UserRow(
                                    rs.getLong("id"), rs.getString("name")),
                            lastId, BATCH_SIZE);

                    if (batch.isEmpty()) {
                        break;
                    }

                    for (var user : batch) {
                        writer.writeValue(json, user);
                    }
                    json.flush();
                    lastId = batch.get(batch.size() - 1).id();
                }

                json.writeEndArray();
            }
        };
    }

    public record UserRow(long id, String name) {}
}
```

- **서버 메모리** — 500은 행 개수다. 한 행이 크거나 동시 다운로드가 많으면 힙 사용량도 커질 수 있다.
- **응답 도중 실패** — 이미 응답이 커밋됐다면 HTTP 상태를 500으로 바꿀 수 없고, 클라이언트가 잘린 JSON을 받을 수 있다. 예제는 실패했을 때 Jackson이 배열을 자동으로 닫지 않도록 설정했다.
- **클라이언트 메모리** — 브라우저에서 `response.json()`을 쓰면 본문 전체를 읽어 파싱한다. 도착하는 대로 건별 처리하려면 스트리밍 JSON 파서나 NDJSON을 고려한다.

## 쉽게 기억하기

한 통의 전화로 명단을 읽어준다고 생각하면 된다. 명단을 500명씩 가져와 같은 전화에서 계속 읽는다. `StreamingResponseBody`는 그 전화에 대고 말할 수 있게 응답 스트림을 건네준다.
**전화 한 통 동안 500명씩 네 번 읽어준다 = HTTP 응답 하나의 본문에 500건씩 네 번 이어 쓴다.**
