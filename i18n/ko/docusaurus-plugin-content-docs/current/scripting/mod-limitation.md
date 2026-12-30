---
sidebar_position: 30
translate_from_version: 2026-08-11
---

# 모드 개발 제한 사항

## API 제한 사항

보안 또는 기술적인 이유로, 현재 버전에서는 모드가 런타임에 특정 API에 접근하는 것을 제한하고 있어요.

### 런타임에 차단되는 패키지

* `UnityEditor`
* `Mono.Cecil`
* `UMod-ModTools`

### 런타임에 차단되는 네임스페이스

* `System.IO.*`
* `System.Reflection`
* `System.Reflection.Emit`
* `Vexe.Fast.Reflection`
* `System.Runtime.InteropServices`
* `RoslynCSharp`
* `RoslynCSharp.*`
* `UMod.AssetSharing`
* `UMod.Bridge`
* `UMod.Debugging`
* `UMod.Moddable`
* `UMod.Moddable.Providers`
* `UMod.Scripting`
* `UMod.Scripting.Runtime`
* `UMod.Settings`

### 런타임에 차단되는 타입

* `System.AppDomain`
* `System.Threading.Process`
* `System.Diagnostics.Process`
* `UMod.Mod` (`UMod.ModHost`는 제외)

### 런타임에 차단되는 멤버

* `UnityEngine.Application.Quit`
* `UMod.ModHost.AllLoadedModHosts`
* `UMod.ModHost.AllModHosts`

### 런타임 동작이 변경된 멤버

이번 버전에는 새로운 보안 메커니즘이 도입되었어요. 일부 Unity API는 제한된 API 목록에서 제외되지만, 이러한 API를 호출할 때는 여전히 일정한 제한이 적용돼요. 더 많은 API를 사용할 수 있도록 계속 작업할 예정이에요.

* `UnityEngine.Application.OpenURL`
  (더 이상 사용되지 않는(deprecated) 제한된 API인 `Warudo.Core.Utils.ApplicationHelper.SafeOpenURL`은 이제 별도의 변경 없이 `UnityEngine.Application.OpenURL`을 직접 호출해요.)

  * 이 API는 이제 `http`, `https`, `mailto`, `file` 프로토콜만 허용해요.
  * URL은 완전한 형식의 URL(fully qualified URL)이어야 해요.
  * `file` 프로토콜을 사용할 때는 Warudo 데이터 폴더 안에 실제로 존재하는 파일과 디렉토리에만 접근할 수 있어요.
  * Warudo 데이터 폴더 안의 `Binaries`, `Clients`, `Playground`, `Plugins` 디렉토리와 그 모든 하위 디렉토리에는 접근할 수 없어요.
  * `.`이나 `..` 같은 경로를 사용해 상위 디렉토리로 이동하는 것은 금지돼요.

### 완화 모드(Relaxed Mode)에서 허용되는 멤버

이번 버전에는 새로운 모드 로딩 메커니즘이 도입되어, 잠재적으로 위험할 수 있는 특정 API를 이제 사용자의 동의를 받아 사용할 수 있어요.

*아직 없어요.*

:::caution

P/Invoke는 전역적으로 비활성화되어 있어요.

:::

## 셰이더 제한 사항

내장 렌더링 파이프라인(BiRP) 모드에서는 커스텀 셰이더를 사용할 수 있어요.

Warudo Pro의 Universal Render Pipeline(URP) 모드에서는 현재 Render Feature를 사용하는 셰이더가 기본적으로 지원되지 않아요. 호환성 지원을 받으려면 셰이더 제작자가 저희 기술 지원팀에 문의해야 해요. 이 제한 사항은 향후 변경될 수 있어요.

현재 지원되는 URP 셰이더는 다음과 같아요:

* Unity 내장 URP 셰이더
* NiloToon
* PotaToon

## 제한 사항에 대하여

저희는 Warudo 모드 개발 환경을 지속적으로 개선하고 있어요. 향후 릴리스에서는 일부 제한을 없애거나, 해당 함수를 재작성해 접근을 제어하거나, 더 많은 대안을 제공할 수 있어요. 또한 현재 이러한 제한을 우회해야만 하는 특수한 사용 사례를 위한 해결책도 제공할 계획이에요.

<AuthorBar authors={{
  creators: [
    {name: 'LiYin', github: 'cubesky'}
  ],
  translators: [
    {name: 'Onev', github: 'OneVth'},
  ],
}} />
