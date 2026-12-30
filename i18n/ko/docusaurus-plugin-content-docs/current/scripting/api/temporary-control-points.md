---
sidebar_position: 140
translate_from_version: 2026-09-19
---

# 임시 제어점 {#control-points}

임시 제어점은 특정 에셋을 편집할 때 씬에 나타나는, 드래그할 수 있는 작은 핸들이에요. 예를 들어, **[캐릭터](../../assets/character)의 Key Motion 편집에 나오는 본 핸들**이 있어요. 이를 뒷받침하는 시스템인 `Context.TemporaryControlPointManager`는 여러분의 플러그인과 에셋에서도 사용할 수 있어요. 씬에 잠시 사용할 점들을 선언하면, 매니저가 클릭, 선택, 변환 기즈모를 사용한 드래그를 처리하고, 여러분이 제공한 콜백을 통해 결과를 다시 기록해요.

일반적인 사용 사례로는 곡선/경로 만들기, 장식 배치하기, 스켈레톤 포즈 잡기 등 "뷰포트에서 드래그해 몇 가지 값을 편집하는" 모든 작업이 있어요.

:::info
매니저 자체는 그리기나 기즈모에 대해 아무것도 알지 못해요. 렌더링과 변환 기즈모는 두 개의 훅(`CanvasFactory`와 `GizmoAdapter`)을 통해 주입돼요. 아래의 [전체 예시](#example)에서는 Warudo에 이미 포함된 **ALINE** 선 그리기 라이브러리와 씬 변환 기즈모를 재사용해 두 가지를 모두 연결하므로, 처음부터 직접 만들 필요가 없어요.
:::

:::warning
ALINE은 Warudo에 번들로 포함되어 있지만, **모드 스크립트에서 기본적으로 참조되지는 않아요**. 사용하려면 모딩 SDK 프로젝트에 ALINE 패키지를 임포트하세요. ([파티클 모드에서 Asset Store 패키지를 임포트하는 것](../creating-your-first-plugin-mod)과 같은 방법이에요.) 런타임에는 스크립트가 Warudo에 포함된 ALINE에 자동으로 연결되므로, 모드와 함께 추가로 배포되는 것은 없어요.
:::

## 단일 세션 모델 {#session}

**활성 세션은 한 번에 하나**만 존재해요. 세션을 획득하면 이전에 활성화되어 있던 세션은 종료되고 비활성화돼요. 덕분에 두 편집 모드가 뷰포트와 기즈모를 두고 충돌하지 않아요.

```csharp
var manager = Context.TemporaryControlPointManager;
if (!manager.IsOwnedBy(this)) {
    var session = manager.BeginSession(this, new TemporaryControlPointManager.SessionOptions {
        Name = "My Handles",
        // ...see below
    });
}
```

- **`BeginSession(object owner, SessionOptions options)`**: 이전 세션을 종료하고 새 세션을 반환해요. `owner`에는 세션을 만드는 엔티티(`this`)를 전달하세요. 소유자가 Unity 오브젝트이고 파괴되면(예: 에셋이 삭제되는 경우), 세션은 자동으로 해제돼요.
- **`session.IsActive`**: 새 세션이 시작되거나, 씬이 닫히거나 전환되거나, `session.Dispose()`를 호출하면 세션은 비활성화돼요. 캐시해 둔 세션을 사용하기 전에는 항상 이 값을 확인하세요.
- **`SessionOptions.Ended`**: 어떤 이유로든 세션이 종료되면 호출돼요. 편집 모드에서 변경한 상태를 복원하는 데 사용하세요.
- **`Reset()`** 메서드는 씬이 로드될 때 자동으로 호출되고, 매니저는 모든 플러그인과 에셋이 업데이트된 후 **매 프레임 스스로 업데이트**해요. 이 메서드들을 직접 호출할 일은 없어요.

:::tip
`Ended` 콜백 안에서 `BeginSession`을 호출하면 예외가 발생해요. 세션을 잃은 직후 다시 획득해야 한다면, 대신 `OnUpdate()`에서 하세요.
:::

## 점과 연결 선언하기 {#declaring}

**점**은 포즈에 바인딩된 제어 핸들이에요. 점은 데이터를 직접 저장하지 않고, 여러분이 제공한 델리게이트를 통해 `Pose`(위치 + 회전 + 크기)를 읽고 써요. 따라서 실제 데이터는 `Transform`, `List<Pose>`의 요소, 직렬화된 배열 등 무엇이든 될 수 있어요:

```csharp
session.DeclarePoint(
    id: i,                                        // any unique object: int, string, enum, tuple...
    poseGetter: () => MyPoints[i],                // reads the current pose (local space of VirtualRoot)
    poseSetter: pose => MyPoints[i] = pose,       // omit for a read-only (non-draggable) point
    options: new TemporaryControlPointManager.PointOptions {
        Name = $"Point {i}",
        Style = new TemporaryControlPointManager.PointStyle {
            Color = Color.cyan,
            Radius = 0.02f,                       // world-space radius of the drawn circle
            HitRadius = 24f,                      // screen-pixel radius for mouse picking
        },
    });

// Optional: draw a line between two points (e.g. segments of a path)
session.DeclareConnection("seg-0", fromId: 0, toId: 1);
```

같은 `id`를 다시 선언하면 기존 점이 그 자리에서 **업데이트**돼요(델리게이트와 옵션이 교체돼요). 그래서 매 프레임 또는 데이터가 변경될 때 전체 점을 쉽게 새로 고칠 수 있어요. 그 밖의 메서드로는 `RemovePoint(id)`(연결된 선도 함께 제거), `ClearPoints()`, 그리고 선에 사용하는 `DeclareConnection` / `RemoveConnection` / `ClearConnections`가 있어요.

:::tip
`poseSetter`가 없는 점도 화면에 그려지고 마우스를 올리면 반응하지만, 드래그할 수 없고 선택 항목에 허용되는 작업을 정할 때도 반영되지 않아요. "참고용" 마커로 사용하세요.
:::

## 선택하기 {#selecting}

기본적으로 매니저는 마우스 왼쪽 버튼을 사용해요. 점을 클릭하면 선택되고, Shift+클릭하면 선택 항목에 추가되거나 제거되며, 빈 공간을 클릭하면 선택이 해제돼요(`AllowEmptySelection`이 `true`인 경우). 버튼을 누르고 떼는 동안 포인터가 `ClickMovementThreshold` 픽셀보다 적게 움직였을 때만 클릭으로 인식하므로, 카메라 드래그에는 영향을 주지 않아요.

`SessionOptions`의 두 가지 훅을 통해 알림을 받을 수 있어요:

```csharp
SelectionChanging = change => change.Current.Count <= 1,  // veto: enforce single selection
SelectionChanged  = change => Debug.Log($"Now selected: {string.Join(", ", change.Current)}"),
```

- **`SelectionChanging`**: 선택이 변경되기 전에 호출돼요. `false`를 반환하면 변경을 거부해요(코드로 선택할 때도 적용돼요).
- **`SelectionChanged`**: 변경된 후에 호출돼요. `change.Source`로 변경의 원인이 `User`(사용자), `Programmatic`(코드 호출), `PointRemoved`(점 제거), `DeclarationsCleared`(선언 초기화) 중 무엇인지 알 수 있어요.
- 선택된 ID는 언제든지 `session.SelectedIds`로 읽을 수 있고, `session.HoveredId`는 현재 마우스 아래에 있는 점을 알려줘요.
- `session.SetSelection(ids)` / `ClearSelection()`을 사용하면 코드에서 선택을 제어할 수 있어요(예: UI 목록에서).

## 드래그하기: 작업과 제약 {#dragging}

점이 선택되면, 매니저는 보이지 않는 **피벗** 게임 오브젝트를 선택 위치에 배치하고 `GizmoAdapter`를 통해 변환 기즈모에 넘겨요. 기즈모를 드래그하면 선택된 모든 점이 캡처된 스냅샷을 기준으로 상대적으로 움직여요. 무엇을 어떻게 드래그할 수 있는지는 두 가지 플래그 집합으로 제어해요:

| 옵션 | 의미 |
| --- | --- |
| `SessionOptions.AllowedOperations` / `PointOptions.AllowedOperations` | 허용되는 기즈모 모드: `Move`, `Rotate`, `Scale`(플래그). 실제로는 세션 수준과 점 수준 설정의 교집합이 적용돼요. |
| `PointOptions.WritableChannels` | 실제로 다시 기록되는 포즈 채널: `Position`, `Rotation`, `Scale`. 예를 들어, 궤도 회전만 가능하고 높이는 바꿀 수 없는 점: `AllowedOperations = Rotate`, `WritableChannels = Rotation`. |
| `SessionOptions.PivotMode` | `Center`(선택된 점들의 평균) 또는 `LastSelected`(가장 최근에 선택한 점에 피벗을 배치하며, 본 계층 구조에 적합해요). |

모든 드래그의 시작과 끝에는 다음 두 콜백이 호출돼요:

```csharp
TransformStarted  = change => { /* change.Operation, change.PointIds */ },
TransformFinished = change => { if (change.Changed) MarkDirty(); },
```

사용자가 기즈모를 잡았지만 실제로 아무것도 움직이지 않았다면 `TransformFinished.Changed`는 `false`예요. 불필요한 키프레임이나 실행 취소 기록을 남기지 않는 데 유용해요.

## 그리기 {#drawing}

`SessionOptions.CanvasFactory`는 활성 카메라(`CameraProvider`에서 가져온 카메라)와 함께 프레임마다 한 번 호출되며, `Canvas`를 반환해야 해요. `Canvas`는 선/원 그리기 델리게이트를 감싸는 얇은 래퍼예요.

아래 패턴은 **ALINE**을 사용해요. 먼저 SDK 프로젝트에 ALINE 패키지를 임포트하고(이 페이지 상단의 경고 참고), `using Drawing;`을 추가하세요. 권장하는 패턴은 프레임마다 빌더를 만들고, 편집 카메라를 대상으로 지정한 다음, 캔버스를 해제할 때 빌더도 함께 해제하는 거예요:

```csharp
CameraProvider = () => Context.PluginManager.GetPlugin<CorePlugin>().MainCamera,
CanvasFactory = camera => {
    var draw = DrawingManager.GetBuilder(true);
    draw.cameraTargets = new[] { camera };
    draw.PushDuration(0f);   // commands live for this frame only
    return new TemporaryControlPointManager.Canvas(
        (from, to, color, width) => {
            draw.PushLineWidth(width, false);
            try { draw.Line(from, to, color); } finally { draw.PopLineWidth(); }
        },
        (center, normal, radius, color) => draw.SolidCircle(center, normal, radius, color),
        () => {
            try { draw.PopDuration(); } finally { draw.Dispose(); } // called by the manager at end of frame
        }
    );
},
```

캔버스에서는 `Line`, `Polyline`, `Bezier`(2차 및 3차), `DashedLine`, `SolidCircle`을 호출할 수 있어요. 기본적으로 점은 상태(일반 / 마우스 오버 / 선택됨)에 따라 색이 다른 속이 찬 원으로, 연결은 직선으로 렌더링돼요. `PointOptions` / `ConnectionOptions`에 커스텀 `Draw` 콜백을 전달하면 각각 재정의할 수 있어요:

```csharp
Draw = context => {
    var color = context.Selected ? Color.orange : context.Hovered ? Color.yellow : Color.white;
    context.Canvas.SolidCircle(context.WorldPose.Position, context.Camera.transform.forward, 0.02f, color);
},
```

그리기 컨텍스트는 `PointerHeld`("드래그하는 동안 밝게" 같은 효과에 유용해요)도 제공하고, 연결의 경우 양 끝점의 월드 포즈도 제공해요. 연결은 점보다 먼저 그려져요. 콜백에서 발생한 예외는 로그에 기록되며 프레임을 중단시키지 않아요.

## 일시 중지 및 취소 {#pausing}

- **`SessionOptions.Enabled`**: `false`를 반환하면 세션(과 선택 항목)은 그대로 유지하면서 모든 상호작용과 그리기를 일시 중지해요. 예를 들어, 다른 모달이 열려 있는 동안 사용할 수 있어요.
- **`session.Dispose()`**: 편집 모드를 종료하고 `Ended` 훅을 통해 상태를 복원해요.
- 다른 코드에서는 `manager.IsOwnedBy(someOwner)`와 `manager.ActiveSession`으로 여러분이 채널을 점유하고 있는지 확인할 수 있어요.

## 전체 예시 {#example}

바닥에 있는 점 목록을 편집하는 독립적인 플러그인이에요. `Add Point`는 핸들을 추가하고, 핸들을 클릭하고 드래그하면 데이터가 편집되며, 실제로 변경된 것이 있으면 `TransformFinished`가 알려줘요. Warudo의 기즈모를 재사용하므로 핸들은 내장 편집기와 똑같이 동작해요.

```csharp
using System.Collections.Generic;
using Drawing;                                    // ALINE — import the package into your SDK project first
using RuntimeGizmos;                              // The gizmo types used below
using UnityEngine;
using Warudo.Core;
using Warudo.Core.Attributes;
using Warudo.Core.Plugins;
using Warudo.Plugins.Core;                        // CorePlugin, for the camera + gizmo
using TCPP = Warudo.Core.Utils.TemporaryControlPointManager;

[PluginType(Id = "com.example.pointeditor", Name = "Point Editor", Version = "1.0.0")]
public class PointEditorPlugin : Plugin {

    private TCPP.Session session;
    private readonly List<TCPP.Pose> points = new();

    private CorePlugin Core => Context.PluginManager.GetPlugin<CorePlugin>();

    [Trigger]
    public void AddPoint() {
        points.Add(new TCPP.Pose(new Vector3(points.Count * 0.5f - 1f, 0.05f, 0f)));
        RefreshPoints();
    }

    [Trigger]
    public void BeginEditing() {
        if (session is { IsActive: true }) return;
        session = Context.TemporaryControlPointManager.BeginSession(this, new TCPP.SessionOptions {
            Name = "Point Editor",
            AllowedOperations = TCPP.TransformOperations.Move,   // no rotate/scale handles
            CameraProvider = () => Core.MainCamera,
            CanvasFactory = CreateCanvas,
            Gizmo = CreateGizmoAdapter(),
            TransformFinished = change => {
                if (change.Changed) Debug.Log($"Points moved: {string.Join(", ", change.PointIds)}");
            },
            Ended = _ => session = null,
        });
        RefreshPoints();
    }

    [Trigger]
    public void EndEditing() => session?.Dispose();

    private void RefreshPoints() {
        if (session is not { IsActive: true }) return;
        session.ClearPoints();
        for (var i = 0; i < points.Count; i++) {
            var index = i; // capture for the delegates
            session.DeclarePoint(index,
                () => points[index],
                pose => points[index] = pose,
                new TCPP.PointOptions { Name = $"Point {i}" });
            if (i > 0) session.DeclareConnection($"seg-{i}", i - 1, i);
        }
    }

    // ---- Drawing: one ALINE builder per frame ----

    private TCPP.Canvas CreateCanvas(Camera camera) {
        var draw = DrawingManager.GetBuilder(true);
        draw.cameraTargets = new[] { camera };
        draw.PushDuration(0f);
        return new TCPP.Canvas(
            (from, to, color, width) => {
                draw.PushLineWidth(width, false);
                try { draw.Line(from, to, color); } finally { draw.PopLineWidth(); }
            },
            (center, normal, radius, color) => draw.SolidCircle(center, normal, radius, color),
            () => {
                try { draw.PopDuration(); } finally { draw.Dispose(); }
            });
    }

    // ---- Gizmo: hand the session's pivot to Warudo's scene gizmo ----

    private TCPP.GizmoAdapter CreateGizmoAdapter() {
        var transformGizmo = Core.TransformGizmo;
        return new TCPP.GizmoAdapter {
            Attach = (pivot, onPivotChanged) => transformGizmo.AddTarget(pivot, onPivotChanged, gizmo => {
                gizmo.maxUndoStored = 0;                    // the session owns the data, no gizmo undo
                gizmo.fromCamera = Core.MainCamera;
                gizmo.manuallyHandleGizmo = false;
                gizmo.transformType = Core.GizmoTransformType;
                gizmo.space = Core.GizmoTransformSpace;
            }),
            Detach = pivot => {
                if (pivot != null) transformGizmo.RemoveTarget(pivot);
            },
            IsTransforming = pivot => transformGizmo.GetInternalGizmo(pivot)?.isTransforming ?? false,
            GetOperation = pivot => {
                var gizmo = transformGizmo.GetInternalGizmo(pivot);
                var type = gizmo != null
                    ? (gizmo.isTransforming ? gizmo.transformingType : gizmo.transformType)
                    : Core.GizmoTransformType;
                return type switch {
                    TransformType.Move => TCPP.TransformOperation.Move,
                    TransformType.Rotate => TCPP.TransformOperation.Rotate,
                    TransformType.Scale => TCPP.TransformOperation.Scale,
                    _ => TCPP.TransformOperation.None,
                };
            },
            SetOperation = operation => Core.GizmoTransformType = operation switch {
                TCPP.TransformOperation.Move => TransformType.Move,
                TCPP.TransformOperation.Rotate => TransformType.Rotate,
                TCPP.TransformOperation.Scale => TransformType.Scale,
                _ => Core.GizmoTransformType,
            },
            GetCoordinateSpace = pivot => {
                var gizmo = transformGizmo.GetInternalGizmo(pivot);
                var space = gizmo != null ? gizmo.GetProperTransformSpace() : Core.GizmoTransformSpace;
                return space == TransformSpace.Global
                    ? TCPP.TransformCoordinateSpace.Global
                    : TCPP.TransformCoordinateSpace.Local;
            },
        };
    }
}
```

:::info
세션이 활성화되어 있는 동안, 기즈모는 내장 편집기와 마찬가지로 사용자의 전역 Move/Rotate/Scale 및 카메라 설정을 따라요. 사용자가 동시에 씬 오브젝트를 선택하지 못하게 하려면, 일반 선택 기즈모를 숨기거나 별도의 토글로 편집 모드를 제어하는 것을 고려해 보세요. `SessionOptions.Enabled`를 참고하세요.
:::

<AuthorBar authors={{
  creators: [
    {name: 'LiYin', github: 'cubesky'}
  ],
  translators: [
    {name: 'Onev', github: 'OneVth'},
  ],
}} />
