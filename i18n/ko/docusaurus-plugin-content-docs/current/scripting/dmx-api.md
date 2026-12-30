---
sidebar_position: 15
translate_from_version: 2026-08-11
---

# DMX 조명 제어

:::info

이 기능은 [Warudo Pro](../pro.md)에서만 사용할 수 있어요.

:::

Warudo는 Art-Net을 통해 DMX 데이터를 수신할 수 있어요. DMX 조명 컨트롤러로 씬 안의 오브젝트를 제어하거나, Mod API로 DMX 채널을 커스텀 동작에 매핑할 수 있어요.

Art-Net 플러그인은 `PluginRouter`를 통해 DMX 데이터를 브로드캐스트해요. 모드는 `Warudo.Plugins.ArtNet`에 연결해 각 유니버스(Universe)의 채널 값을 수신할 수 있어요.

## DMX 데이터를 수신하는 모드 만들기

먼저, 환경 모드나 다른 유형의 모드 안에 플러그인을 만드세요. 다음 예시는 ID가 `YourName.Environment.Plugin`인 플러그인을 등록해요:

```csharp
using Warudo.Core.Attributes;
using Warudo.Core.Plugins;

[PluginType(Id = "YourName.Environment.Plugin")]
public class EnvPlugin : Plugin
{
}
```

다음으로, `PluginRouter`를 통해 DMX 데이터를 수신하고 채널 값을 씬 안의 오브젝트에 매핑하는 `MonoBehaviour`를 만드세요.

다음 예시는 유니버스 0을 수신하고, 처음 세 개의 DMX 채널(배열 인덱스 0–2, 값의 범위는 0–255)을 오브젝트의 X, Y, Z축 회전에 매핑해요:

```csharp
using System;
using UnityEngine;
using Warudo.Core;
using Warudo.Core.Plugins;

public class DMXReceiver : MonoBehaviour
{
    public class DmxEvent : Warudo.Core.Events.Event
    {
        public int Universe { get; set; }
        public int[] Channel { get; set; }
    }

    private Guid dmxConnection;

    private void OnEnable()
    {
        Plugin targetPlugin = Context.PluginManager.GetPlugin("YourName.Environment.Plugin");
        dmxConnection = Context.PluginRouter.ConnectSlot<DmxEvent>(
            targetPlugin,
            "Warudo.Plugins.ArtNet",
            (dmx, source) =>
            {
                if (dmx.Universe != 0)
                {
                    return;
                }

                int channel1 = dmx.Channel[0];
                int channel2 = dmx.Channel[1];
                int channel3 = dmx.Channel[2];

                transform.eulerAngles = new Vector3(
                    channel1 / 255f * 360f,
                    channel2 / 255f * 360f,
                    channel3 / 255f * 360f
                );
            }
        );
    }

    private void OnDisable()
    {
        Context.PluginRouter.DisconnectSlot(dmxConnection);
    }
}
```

`.warudo` 파일을 빌드한 다음, Warudo 데이터 폴더 안의 씬 디렉토리에 넣으세요.

## Art-Net 수신기 설정하기

Warudo 에디터에서 **Art-Net Receiver**를 추가하고 활성화하세요. DMX 컨트롤러가 사용하는 네트워크 주소를 입력하거나, 기본 설정을 그대로 사용하세요.

:::tip

기본적으로 Art-Net Receiver는 멀티캐스트 주소 `239.255.0.1:6454`를 사용해요.

:::

![](/doc-img/art-net-receiver.png)

수신기가 활성화되면, Warudo는 수신한 Art-Net DMX 데이터를 씬 안의 모드로 전송해요.

## Art-Net 채널 다시 매핑하기

컨트롤러의 채널이 모드에서 사용하는 채널과 일치하지 않는다면, 채널을 다시 매핑할 수 있어요. 예를 들어, 컨트롤러의 채널 1을 모드의 채널 3에 매핑할 수 있어요.

**Send Channel Data Directly**를 비활성화한 다음, 채널 리매핑 테이블을 편집하세요:

![](/doc-img/art-net-remap-channel.png)

리매핑은 데이터가 모드로 전송되기 전에 적용되므로, 모드는 리매핑된 채널 데이터를 받게 돼요.

<AuthorBar authors={{
  creators: [
    {name: 'LiYin', github: 'cubesky'}
  ],
  translators: [
    {name: 'Onev', github: 'OneVth'},
  ],
}} />
