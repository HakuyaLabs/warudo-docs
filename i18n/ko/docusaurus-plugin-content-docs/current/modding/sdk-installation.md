---
sidebar_position: 1
translate_from_version: 2026-08-11
---

# Unity & Warudo SDK 설치

이 페이지에서는 **Unity Editor**와 **Warudo SDK**를 단계별로 설치하는 방법을 안내할거에요.

---

:::info

현재 **64-bit Windows** 시스템만 지원돼요.

:::

:::note

Unity 웹사이트와 Unity Hub는 계속 바뀌기 때문에, 일부 명칭과 위치가 이 페이지의 스크린샷과 조금 다를 수 있어요.

:::

## 1단계 - Unity Hub 설치

먼저, **Unity Hub**를 다운로드해야 해요. (보통 최신 버전이면 괜찮아요.)  
Unity Hub는 서로 다른 버전의 Unity Editor와 그 버전의 프로젝트를 관리하는 데 사용하는 소프트웨어예요.

[**Unity 공식 웹사이트**](https://unity.com)를 열고 아래 이미지의 빨간 상자 중 하나를 클릭해서 Unity Hub를 다운로드하세요. 다운로드를 진행하려면 Unity 계정이 필요할 수 있어요.

![](/doc-img/en-sdk-installation-1.png)

다운로드한 UnityHubSetup.exe 파일을 실행해 원하는 경로에 설치하세요.
설치 후, Unity Hub가 정상적으로 열리는지 확인해 주세요.

![](/doc-img/sdk-installation-2.png)

로그인 후, Unity Hub는 자동으로 최신 장기 지원(LTS) 버전의 Unity Editor를 다운로드하라고 제안해요.
하지만 Warudo는 이 버전을 사용하지 않으니, **Skip installation**를 클릭하는 것이 좋습니다.

만약 해당 버전을 설치하고 싶다면, 설치 경로를 `...\<version>` (예를 들어, `D:\Softwares\Unity\2021.3.18f1`)로 변경하는 것을 강력히 권장해요.  
이렇게 하면 **여러 버전**의 Unity Editor를 더 편리하게 관리할 수 있고, 기본 설치 경로인 `C:\Program Files\Unity\Hub\Editor`를 사용하지 않게 됩니다.

![](/doc-img/sdk-installation-3.png)

Unity의 개인용 에디션 사용 조건을 충족하는 경우, 이 단계에서 개인 라이선스를 활성화하고 받을 수 있어요.

![](/doc-img/sdk-installation-4.png)

이전 단계에서 활성화를 건너뛰었거나 활성화가 실패한 경우, 나중에 Unity Hub에서 라이선스를 수동으로 활성화할 수도 있어요.

![](/doc-img/sdk-installation-5.png)

![](/doc-img/sdk-installation-6.png)

![](/doc-img/sdk-installation-7.png)

Unity Hub의 언어는 **Preferences → Appearance**에서 변경할 수 있어요.

![](/doc-img/sdk-installation-8.png)

## 2단계 - Unity Editor 설치

다음으로 Unity Editor 설치 프로그램을 다운로드해야 하는데, 반드시 **2021.3.45f2** 버전 이어야 해요.

Warudo SDK와 호환되려면 정확히 이 패치 버전이 필요하며, 다른 버전으로 대체할 수 없어요. 다음과 같은 절차를 따르세요:

1. [Unity Download Archive](https://unity.com/releases/editor/archive)로 이동합니다;
2. **2021** 탭에서 **2021.3.45f2 (Oct 3, 2025)** 버전을 찾습니다;
3. **INSTALL**을 클릭합니다;
![](/doc-img/sdk-installation-9.png)
4. 브라우저가 Unity Hub를 열려고 하면 **Open**을 선택합니다;
5. 열린 Unity Hub 창에서 **Continue**를 클릭한 다음, **Install**을 클릭합니다;
6. 설치 과정은 다소 시간이 걸리니 인내심을 가지고 기다리세요.

**`4.`가 실패하거나 Unity를 수동으로 설치하고 싶다면, `2.`로 돌아가 다음과 같이 진행하세요:**

3. **See all**을 클릭합니다;
4. **Windows**를 클릭해 설치 프로그램을 다운로드합니다. (파일 이름은 `UnitySetup64-2021.3.45f2.exe`와 비슷하고, 약 3~4 GiB 크기);
![](/doc-img/sdk-installation-13.png)
5. 다운로드한 설치 프로그램을 실행해 설치를 시작합니다.  
기본 설치 위치는 `C:\Program Files\Unity 2021.3.45f2`일 수 있으며, 설치 경로는 변경할 수 있지만 여러 Unity 버전을 관리할 때 헷갈리지 않도록 경로에 버전 번호를 포함하는 것이 좋습니다. (예를 들어, `D:\Softwares\Unity\2021.3.45f2`)  
설치 과정은 다소 시간이 걸리니 인내심을 가지고 기다리세요.
6. 설치가 완료된 후 Unity Hub를 엽니다;
7. **Installs → Locate**로 이동합니다;
8. 설치한 에디터 폴더에서 `Editor` 하위 폴더를 찾아 `Unity.exe` 파일을 선택합니다;
9. **Select Editor**를 클릭합니다.

이제 Unity Hub에서 `2021.3.45f2` 버전의 Unity.exe가 정상적으로 표시될 거예요.

![](/doc-img/sdk-installation-10.png)

## 3단계 - Warudo SDK 다운로드 및 임포트

Unity에 Warudo SDK를 설정하는 방법에는 두 가지가 있어요: 

- Unity Package Manager로 패키지를 임포트하는 방법 (추천)
- 모드 프로젝트 템플릿을 다운로드하는 방법

프로젝트를 최신 Warudo Mod SDK 릴리스에 맞춰 유지하기 쉬운 Package Manager 방법을 강력히 권장해요.  
GitHub 연결이 불안정하다면, 대신 템플릿 프로젝트를 사용할 수 있어요.

### 방법 A — Unity Package Manager (추천)

:::tip

프로젝트를 최신 버전의 Warudo Mod SDK로 유지하려면 이 방법을 사용하세요.

:::

설치하기 전에, **File → Build Settings... → Player Settings... → Other Settings → Api Compatibility Level**이 **.NET Framework**로 설정되어 있고 **Assembly Version Validation**이 체크 해제되어 있는지 확인하세요.  
(이 페이지는 **Edit → Project Settings → Player → Other Settings**에서도 열 수 있어요.)

![](/doc-img/en-mod-sdk-2.webp)

Unity 프로젝트를 열고 **Window → Package Manager**를 선택하세요. Package Manager 창의 왼쪽 상단에 있는 **+** 버튼을 클릭하고 **Add package from git URL...** 항목을 선택하세요.
그런 다음, 아래 URL을 입력하세요:

```
https://github.com/HakuyaLabs/Warudo-Mod-Tool.git#upm/latest
```

GitHub에 안정적으로 접속할 수 없다면, tarball 파일을 다운로드한 뒤

<div className="file-box">
<a href="/sdk/Warudo-Mod-Tool-0.14.5.1.tgz" target="_blank">Warudo-Mod-Tool-0.14.5.1.tgz</a>
</div>

**Add package from tarball...** 항목을 대신 사용하세요.

**Add**를 클릭하면 Unity가 패키지를 다운로드하고 설치해요. Unity에서 사전 빌드된 패키지나 변환에 관한 메시지가 표시되면 **Yes**를 선택하고, 패키지 임포트가 끝날 때까지 기다리세요.

:::warning

`No 'git' executable was found. Please install Git on your system then restart Unity and Unity Hub`와 비슷한 오류 메시지가 나타난다면, 시스템에 Git이 설치되어 있지 않은 것입니다. [https://git-scm.com/download](https://git-scm.com/download)에서 Git을 다운로드해 설치한 후 Unity와 Unity Hub를 재시작하세요.  
![](/doc-img/en-mod-sdk-1.webp)

:::

:::tip

Package Manager로 Warudo SDK를 설치했다면, 패키지를 선택하고 **Update**를 클릭해 최신 버전으로 업그레이드할 수 있어요.

:::

### 방법 B — 모드 프로젝트 템플릿

[Warudo SDK 0.14.5.1 Modding Project.zip](https://files.warudo.app/modsdk/Warudo%20SDK%200.14.5.1%20Modding%20Project.zip)

1. 위의 zip 파일을 **다운로드**한 후, 내용을 원하는 위치에 **압축 해제**하세요. 예를 들어, `D:\Softwares\Unity\2021.3.45f2\Projects\WarudoModding` 같은 경로로 해제할 수 있어요.
2. Unity Hub에서 **Add**(또는 **Open**) 버튼을 클릭하고, 위에서 선택한 폴더를 선택하세요.
3. 프로젝트를 여세요. 처음 실행할 때는 Unity가 에셋을 임포트하는 데 몇 분 정도 걸릴 수 있어요.

프로젝트 로딩이 끝나면, 콘솔에서 오류가 있는지 확인하세요. 몇 가지 경고가 표시될 수 있는데, 이는 정상이에요. 오류가 없다면 SDK가 올바르게 설치된 것이니, 이제 첫 모드를 만들 준비가 됐어요.

![](/doc-img/sdk-installation-11.png)

:::tip

콘솔에 오류가 보인다면 **Clear** 버튼을 클릭해 오류가 사라지는지 확인해 보세요. 그래도 문제가 해결되지 않으면, [Discord](https://discord.gg/warudo)나 커뮤니티 채널에서 저희에게 문의하세요.

:::

:::warning

**기존** 프로젝트에 임포트하는 경우, 다음 항목 중 설치된 것이 있다면 해당 폴더를 임포트에서 체크 해제하세요. 그렇지 않으면 컴포넌트가 스텁 파일로 대체됩니다:

- [Dynamic Bones](https://assetstore.unity.com/packages/tools/animation/dynamic-bone-16743) → `Packages/DynamicBone`
- [Final IK](https://assetstore.unity.com/packages/tools/animation/final-ik-14290) → `Plugins/RootMotion/FinalIK`
- [PuppetMaster](https://assetstore.unity.com/packages/tools/physics/puppetmaster-48977) → `Plugins/RootMotion/PuppetMaster`

:::

모든 항목이 오류 없이 임포트되었다면, 이제 [당신의 첫 모드를 만들어보세요](creating-your-first-mod).

---

## 버전 기록

### Warudo SDK 0.14.5.1 (최신)

- Unity 버전: **2021.3.45f2** (2025년 10월 3일)
- Unity 패키지 (Tarball): [Warudo-Mod-Tool-0.14.5.1.tgz](https://docs.warudo.app/sdk/Warudo-Mod-Tool-0.14.5.1.tgz)
- Unity 프로젝트: [Warudo SDK 0.14.5.1 Modding Project.zip](https://files.warudo.app/modsdk/Warudo%20SDK%200.14.5.1%20Modding%20Project.zip)

### Warudo SDK 0.14.3.10

- Unity 버전: **2021.3.45f2** (2025년 10월 3일)
- Unity 패키지 (Tarball): [Warudo-Mod-Tool-0.14.3.10.tgz](https://docs.warudo.app/sdk/Warudo-Mod-Tool-0.14.3.10.tgz)
- Unity 프로젝트: [Warudo SDK 0.14.3.10 Modding Project.zip](https://files.warudo.app/modsdk/Warudo%20SDK%200.14.3.10%20Modding%20Project.zip)

### Warudo SDK 0.12.0

- Unity 버전: **2021.3.18f1** (2023년 2월 1일)
- Unity 패키지 (파일): [Warudo SDK 0.12.0.unitypackage](https://docs.warudo.app/sdk/Warudo%20SDK%200.12.0.unitypackage)
- Unity 프로젝트: [Warudo SDK 0.12.0 Modding Project.zip](https://docs.warudo.app/sdk/Warudo%20SDK%200.12.0%20Modding%20Project.zip)

<AuthorBar authors={{
  creators: [
    {name: 'HakuyaTira', github: 'TigerHix'},
    {name: 'Hane', github: 'hanekit'},
    {name: 'LiYin', github: 'cubesky'},
  ],
  translators: [
    {name: 'Willycho', github: 'Willycho'},
    {name: 'Onev', github: 'OneVth'},
  ],
}} />
