# [랩 09: ACR 및 AKS 구성 및 보안](https://github.com/MicrosoftLearningKorea/AZ500-AzureSecurityTechnologies.ko-kr/blob/main/Instructions/Labs/LAB_09_ConfiguringandSecuringACRandAKS.MD)

# 연습 1 – 작업3 - 1번 ~ 12번
* AKS는 포탈에서 만들지 않는다.
* 만드는 시나리오는 참고만하고, 
* 필히 bash에서 생성 할 것.(실습 첫 항목 참고)
* 실습가이드에 있는 진행 과정만 검토할 것.
* 나머지 작업들도 필히 메모장에 붙여넣기 해서 검토 후 실행할 것.
> az aks create --name MyKubernetesCluster --resource-group AZ500LAB09 --location eastus --no-ssh-key --node-vm-size Standard_DS2_v2 --nodepool-name agentpool --node-count 1 --vm-set-type AvailabilitySet --network-plugin azure --dns-name-prefix MyKubernetesCluster-dns
![image](https://github.com/MicrosoftLearningKorea/AZ500-AzureSecurityTechnologies.ko-kr/assets/24690076/9b891b63-0e9d-469f-b3de-2d59e880ec0f)

# 연습 1 – 작업4 - 2번
* 아래 스크립트를 실행하기 전에 가상네트워크를 포탈에서 따로 미리 만들어 둔다.(다음 이미지 참조)
![image](https://github.com/MicrosoftLearningKorea/AZ500-AzureSecurityTechnologies.ko-kr/assets/24690076/8a31fea3-f18e-4c18-a137-e7a8d4541e0b)
* 아래 가상네트워크를 포탈에서 미리 따로 만들어 둔다.
![image](https://github.com/MicrosoftLearningKorea/AZ500-AzureSecurityTechnologies.ko-kr/assets/24690076/ddd6519e-d263-451f-bc69-301d251b8204)

# 연습 1 – 작업5 - 4번
* Code 편집기에서 ACR이름 수정하기

# 연습 1 – 작업5 - 7번
* 실행하는거 아님.
* 출력 확인용
![image](https://github.com/MicrosoftLearningKorea/AZ500-AzureSecurityTechnologies.ko-kr/assets/24690076/a70de85d-c5d1-44b5-882c-f05c41290622)








