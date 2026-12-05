# github_sync
### Readme : This is a Terraform files repository that azure resource create.
Azure를 위한 Terraform File입니다. 작성시작일자 : 2022.01.31

* azurerm 버전 : v2.93 이후
* azuread 버전 : 미사용
* terraform 버전 : v1.0.10 이후 로 테스트된 것입니다.

제가 사용하려고 만든 것이라 범용적이지 않지만, 기본적인 형태임으로 쉽게 변경하여 사용할 수 있습니다.
모듈화하지 않고 바로바로 해당되는 리소스를 만들기 위한 용도로 작성한 파일입니다.

다수의 사용자와 같이 사용하거나 대규모를 위한 인프라 구성은 좀 더 고민을 많이하고 사용하여야 할것입니다.

## AKS_CNI
이 폴더의 terraform code는 추가적인 테스트가 필요하다. 특히 azuread에 대한 체크가 필요합니다.
최근에 aks의 인증방식이 service principal에서 managed ID로 변경된 것으로 추정한다.

## 2022.08.19
key vault 와 ag_waf 소스를 업데이트 함.
최근에 접근권한으로 managed-id를 사용하는 방식으로 변경되어 사용자계정과 무관하여 리소스의 접근권한을 부여하도록 되어 있다.
waf의 경우에도 FW처럼 별도의 policy 리소스를 생성하여 관리하는 방식으로 변경된 듯하다.

## 2023.04.17
IaaS기반의 SQL AlwaysOn Availability Group를 위한 ADDC용 VM과 MSSQL VM을 생성하는 코드를 생성했다.
MSSQL은 SQL2019-Windows2019의 이미지를 이용하여 Data 및 Log 디스크가 생성되도록 했다. (이 부분이 제일 어려워 많은 날을 여기에 소비했다)
실제 AOAG구성을 위해서는 DC구성하고 컴퓨터객체 및 계정(설치)을 생성하여 구성하는 지난한 과정이 필요하다.
사전준비로 Failover Cluster 객체명과 AOAG 객체명, 그리고 단일 서브넷을 위한 LB연동 목적의 AOAG Listener 객체명이 준비되면 혼선이 적겠다. 

## 2026.12.05
codespace를 사용하여 python test를 진행한 후, 병합시 오류...
error: failed to push some refs 오류는 GitHub 원격 저장소의 내용과 현재 Codespace의 작업 내용이 서로 맞지 않아서 Git이 덮어쓰기를 막을 때 발생합니다. 
주로 GitHub 웹사이트에서 README.md 파일 등을 직접 수정했거나 다른 곳에서 먼저 업로드한 변경 사항이 Codespace에 반영되지 않았을 때 나타납니다.
아래 순서대로 터미널에 명령어를 입력해 해결할 수 있습니다.

1. 가장 안전하고 일반적인 해결 방법 (pull 후 push)
원격 저장소의 최신 내용을 먼저 가져와서 합친 뒤 다시 올리는 방법입니다.
bash
git pull origin master --rebase
git push origin master
2. 강제로 덮어쓰기 (혼자 쓰는 저장소이고 원격 파일이 필요 없을 때)
3. 그 외 확인해 볼 사항
• 커밋 누락 여부: git add .와 git commit -m "메시지"를 먼저 실행하지 않고 바로 git push를 입력해도 이 오류가 발생할 수 있습니다.
• 파일 용량 제한: 100MB가 넘는 대용량 파일이 포함되어 있으면 GitHub에서 업로드를 거부하며 같은 오류를 띄웁니다.
