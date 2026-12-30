---
sidebar_position: 150
translate_from_version: 2026-09-19
---

# 외부 콜백 {#callbacks}

외부 콜백은 플러그인이 **OAuth 방식의 인증 및 계정 연동 플로우**를 완료하는 방법이에요. 더 넓게 보면, Warudo **외부**의 프로그램(웹 페이지, 휴대폰 브라우저, 다른 프로세스)이 일회성 결과를 Warudo 안의 로직으로 돌려주는 방법이기도 해요. "리디렉션 대상"은 Warudo가 대신 호스팅해요. 핸들러를 등록하면 로컬 URL이나 `warudo://` 딥 링크를 받게 되고, 외부 플로우가 그 주소로 돌아오면 쿼리 파라미터가 핸들러로 전달돼요.

외부 WebSocket 채널은 이에 대응하는 지속적인 방식이에요. 요청이 한 번 돌아오고 끝나는 대신, 외부 프로그램이 플러그인과 양방향 연결을 계속 열어 두어요. 예를 들어, 외부 화이트보드/그림 앱이 획을 실시간으로 Warudo에 스트리밍할 수 있어요.

두 가지 모두 `Context.ExternalCallbackManager`가 관리하며, 보통은 `Plugin`이나 엔티티의 편의 메서드를 통해 사용해요:

- **외부 콜백**: 일회용 또는 재사용 가능한 HTTP 핸들러예요. OAuth 리디렉션, "휴대폰에서 이 링크를 여세요" 같은 페어링 코드, 웹훅 방식의 푸시에 적합해요.
- **외부 WebSocket 채널**: 지속적인 동기화를 위한 양방향 상시 데이터 연결이에요.

## 외부 콜백 {#http-callbacks}

### 연동 플로우 {#linking-flow}

일반적인 OAuth/계정 연동 플로우는 다음과 같아요:

1. 플러그인이 `CreateExternalCallback`을 호출하고 `http://localhost:19052/callback/{callbackId}` 같은 `url`을 받아요.
2. 인증을 시작할 때 이 URL을 **리디렉션 URI**로 사용해요. (예: 사용자에게 인증 링크를 보여주거나 브라우저에서 열어 주기)
3. 사용자가 승인하면, 브라우저가 제공자의 파라미터와 함께 콜백 URL로 다시 리디렉션돼요. (예: `?code=abc123&state=xyz`)
4. Warudo가 이 파라미터를 딕셔너리로 담아 핸들러를 호출하고, 브라우저에는 보기 쉬운 내장 상태 페이지("✅ 완료, 이 창을 닫으세요")로 응답해요. 사용자에게 원본 JSON이 보이는 일은 없어요.
5. 핸들러가 `true`를 반환하면 콜백은 스스로 해지돼요. 토큰 교환은 메인 스레드에서 마무리하면 돼요.

### 콜백 만들기 {#creating-a-callback}

```csharp
[Trigger]
public void StartLinking() {
    var callback = CreateExternalCallback(args => {
        // args is a Dictionary<string, string> parsed from the query string,
        // e.g. the ?code=...&state=... the provider redirected back with
        pendingAuthResult = args;
        return Task.FromResult(true);  // consume: the callback revokes itself after this call
    }, "Linking complete! You can close this page.");  // description shown on the success page
    Debug.Log($"Redirect URI: {callback.url}");
}
```

반환된 `ExternalCallback` 오브젝트에는 외부 플로우에 필요한 모든 것이 들어 있어요:

| 속성 | 예시 | 설명 |
| --- | --- | --- |
| `callbackId` | `com.example.myplugin-3f2a…` | 콜백의 고유 ID예요. |
| `url` | `http://localhost:19052/callback/{callbackId}` | HTTP GET 엔드포인트예요. 쿼리 문자열 파라미터가 딕셔너리로 핸들러에 전달돼요. |
| `warudoLink` | `warudo://callback/{callbackId}` | 브라우저나 휴대폰 앱에서 Warudo를 열고, Warudo Link 컴패니언을 통해 호출을 전달하는 딥 링크예요. 플로우가 휴대폰에서 시작될 때 유용해요. |

외부 호출자는 평범한 HTTP 요청만 보내면 돼요. 브라우저 리디렉션이 바로 그런 요청이에요:

```bash
curl "http://localhost:19052/callback/com.example.myplugin-3f2a...?code=abc123&state=xyz"
```

### 일회용 vs. 재사용 {#one-shot}

핸들러는 `Task<bool>`을 반환해요:

- `true`를 반환하면 "처리했고, 이제 끝났다"는 뜻이에요. 콜백은 자동으로 해지되고 이후의 호출은 실패해요. 인증 코드, 페어링 토큰처럼 한 번만 사용해야 하는 결과에 알맞아요.
- `false`를 반환하면 이후의 호출을 위해 콜백이 유지돼요. (예: 반복해서 호출되는 웹훅)

어느 쪽이든 언제든지 콜백을 수동으로 해지할 수 있어요. 사용자가 연동 플로우를 취소하면 다음을 호출하세요:

```csharp
RevokeExternalCallback(callback);      // or RevokeExternalCallback(callback.callbackId)
```

플러그인이 만든 모든 콜백은 플러그인이 파괴될 때 자동으로 해지되므로, 핫 리로딩 과정에서 콜백이 남을까 봐 걱정하지 않아도 돼요.

### 응답 페이지 {#response-page}

리디렉션이 **브라우저**로 돌아오면, Warudo는 JSON 대신 작은 내장 HTML 페이지로 응답해요. 화면 가운데에 상태 카드가 표시되는 페이지예요. 성공하면 `CreateExternalCallback`에 전달한 `description`이 페이지 제목에 표시되고(예: "✅ Linked! You can close this page."), 실패하면 현지화된 메시지가 담긴 오류 카드가 표시돼요. 연동하려는 외부 사이트에는 파싱 로직이 전혀 필요하지 않아요.

:::warning
핸들러는 **백그라운드 스레드**(HTTP 서버 또는 딥 링크 중계 스레드)에서 실행될 수 있어요. 핸들러 안에서 Unity 오브젝트나 씬 상태를 직접 건드리지 말고, 네트워크 토큰 교환도 거기서 시작하지 마세요. 안전한 패턴은 받은 값을 일반 필드에 저장하고 "대기 중" 플래그를 설정한 다음, 실제 작업은 메인 스레드의 `OnUpdate()`에서 하는 거예요:

```csharp
private volatile Dictionary<string, string> pendingAuthResult; // written from the callback thread

public override void OnUpdate() {
    base.OnUpdate();
    var result = pendingAuthResult;
    if (result == null) return;
    pendingAuthResult = null;
    // Now it is safe to touch the scene and start the token exchange
}
```
:::

## 외부 WebSocket 채널 {#websocket-channels}

일회성 요청/응답만으로 부족하다면, 아무 엔티티(에셋, 노드 또는 플러그인)에서나 WebSocket 채널을 만드세요. 예를 들어, Warudo에 **획을 계속 동기화**해야 하는 외부 화이트보드 앱이나, 상태를 돌려받으면서 입력을 보내는 리모컨에 사용할 수 있어요:

```csharp
var channel = CreateWebSocketChannel(async (Send, args) => {
    // args.Data is one message from the external client, e.g. a JSON point: {"x":0.32,"y":0.61}
    pendingStrokes.Enqueue(args.Data);   // ConcurrentQueue<string>; consumed in OnUpdate()
    await Send(Encoding.UTF8.GetBytes("ack"));
});
// channel.websocketUrl => "ws://0.0.0.0:19190"
// channel.channelId    => the value to put in the "Channel" request header
```

외부 클라이언트는 `ws://localhost:19190`에 연결하고, WebSocket 핸드셰이크의 **`Channel` 요청 헤더**로 채널을 식별해요:

```javascript
// Node.js using the `ws` package (browsers cannot set custom handshake headers)
const WebSocket = require("ws");
const ws = new WebSocket("ws://127.0.0.1:19190", {
  headers: { Channel: "my-entity-id-3f2a..." }, // the channelId from CreateWebSocketChannel
});
ws.on("open", () => {
  setInterval(() => ws.send(JSON.stringify(readNextWhiteboardPoint())), 16); // stream strokes
});
ws.on("message", (data) => console.log("Warudo acked:", data.toString())); // "ack"
```

이 연결의 모든 메시지는 핸들러로 전달되고, `Send`는 같은 클라이언트에 바이트를 다시 보내요. 채널은 직접 제거할 때까지 열려 있어요:

```csharp
RemoveWebSocketChannel(channel);
```

:::warning
플러그인 콜백과 달리, WebSocket 채널은 소유한 엔티티가 파괴되어도 자동으로 제거되지 **않아요**. `OnDestroy()`에서 `RemoveWebSocketChannel`을 호출하세요.
:::

:::info
`Channel` 헤더가 없는 연결은 여전히 기존의 원시 메시지 파이프라인(이벤트 버스의 `WebSocketRawMessageEvent`)을 거치므로, 채널을 추가해도 19190 포트를 사용하는 다른 WebSocket 사용자에게는 영향을 주지 않아요.
:::

## 전체 예시 {#example}

OAuth 방식의 리디렉션으로 계정을 연동하고, 획을 실시간으로 동기화하기 위해 화이트보드 채널을 열어 두는 플러그인이에요:

```csharp
using System;
using System.Collections.Concurrent;
using System.Collections.Generic;
using System.Text;
using System.Threading.Tasks;
using UnityEngine;
using Warudo.Core.Attributes;
using Warudo.Core.Plugins;
using Warudo.Core.Server;

[PluginType(Id = "com.example.externalbridge", Name = "External Bridge", Version = "1.0.0")]
public class ExternalBridgePlugin : Plugin {

    private ExternalCallbackManager.ExternalCallback linkCallback;
    private ExternalCallbackManager.ExternalWebSocket whiteboardChannel;

    // Written from callback/client threads, consumed in OnUpdate() on the main thread
    private volatile Dictionary<string, string> pendingAuthResult;
    private readonly ConcurrentQueue<string> pendingStrokes = new();

    // ---------- OAuth-style account linking ----------

    [Trigger]
    public void StartLinking() {
        CancelLinking();
        linkCallback = CreateExternalCallback(args => {
            pendingAuthResult = args;           // e.g. ?code=abc123&state=xyz redirected back
            return Task.FromResult(true);       // authorization codes are single-use
        }, "Linking complete! You can close this page.");
        var redirectUri = Uri.EscapeDataString(linkCallback.url);
        Context.Service.PromptMessage("Link account",
            $"Ask the user to open:\nhttps://example.com/oauth/authorize?client_id=...&redirect_uri={redirectUri}&state=xyz");
    }

    [Trigger]
    public void CancelLinking() {
        if (linkCallback != null) RevokeExternalCallback(linkCallback);
        linkCallback = null;
        pendingAuthResult = null;
    }

    private void HandleAuthResult(Dictionary<string, string> result) {
        // Main thread: exchange result["code"] for an access token (UnityWebRequest, etc.),
        // store it, and update the UI. The callback has already revoked itself.
    }

    // ---------- Persistent whiteboard sync ----------

    [Trigger]
    public void OpenWhiteboard() {
        if (whiteboardChannel != null) CloseWhiteboard();
        whiteboardChannel = CreateWebSocketChannel(async (Send, args) => {
            pendingStrokes.Enqueue(args.Data); // one stroke point per message
            await Send(Encoding.UTF8.GetBytes("ack"));
        });
        Debug.Log($"Point the whiteboard app at {whiteboardChannel.websocketUrl} " +
                  $"with header Channel: {whiteboardChannel.channelId}");
    }

    [Trigger]
    public void CloseWhiteboard() {
        if (whiteboardChannel != null) RemoveWebSocketChannel(whiteboardChannel);
        whiteboardChannel = null;
    }

    // ---------- Main-thread pumping ----------

    public override void OnUpdate() {
        base.OnUpdate();
        var result = pendingAuthResult;
        if (result != null) {
            pendingAuthResult = null;
            HandleAuthResult(result);
        }
        while (pendingStrokes.TryDequeue(out var stroke)) {
            // Parse the JSON point and feed it to the scene — safe here, we are on the main thread
        }
    }

    protected override void OnDestroy() {
        base.OnDestroy();
        CancelLinking();
        CloseWhiteboard(); // WebSocket channels must be removed manually
    }
}
```

## 빠른 참조 {#quick-reference}

| API (`Plugin`에서 사용) | 설명 |
| --- | --- |
| `ExternalCallback CreateExternalCallback(ReceiveCallBack handler)` | 콜백을 등록해요. `handler`는 `async (Dictionary<string, string> args) => bool`이에요. |
| `ExternalCallback CreateExternalCallback(ReceiveCallBack handler, string description)` | 위와 같지만, 브라우저 성공 페이지에 커스텀 제목을 표시해요. |
| `void RevokeExternalCallback(string callbackId)` / `RevokeExternalCallback(ExternalCallback)` | 콜백을 해지해요. 플러그인이 파괴될 때도 해당 플러그인의 모든 콜백이 자동으로 해지돼요. |

| API (모든 `Entity`에서 사용) | 설명 |
| --- | --- |
| `ExternalWebSocket CreateWebSocketChannel(ReceiveWebSocket handler)` | WebSocket 채널을 등록해요. `handler`는 `async (Send, MessageEventArgs args) => void`예요. |
| `void RemoveWebSocketChannel(...)` | 채널을 닫아요. (오브젝트 또는 `channelId`로 지정) |

| 엔드포인트 | 기본값 |
| --- | --- |
| HTTP 콜백 | `http://localhost:19052/callback/{callbackId}` |
| WebSocket | `ws://localhost:19190` (헤더 `Channel: {channelId}` 포함) |
| 딥 링크 | `warudo://callback/{callbackId}` |

<AuthorBar authors={{
  creators: [
    {name: 'LiYin', github: 'cubesky'}
  ],
  translators: [
    {name: 'Onev', github: 'OneVth'},
  ],
}} />
