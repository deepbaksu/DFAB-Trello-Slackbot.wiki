# 딥백수 슬랙 트렐로 자동 연동 슬랙봇 생성 프로젝트
    
딥러닝을 공부하는 청년백수 모임에서 진행하는 개인 일정에 Agile 방법론 적용하기에서 사이드 프로젝트로 진행하는 프로젝트입니다.

## 1. 개요

현재 개인 일정에 Agile을 방법론 적용하기는 Slack과 Trello를 이용하여 진행하고 있습니다.
이를 사용하다보니 반복적일들 (Slack Message / 카드 등록 및 member assign)이 부담이 되어졌다고 느꼈기 때문에
이를 자동화하기 위한 사이드 프로젝트를 진행합니다.

## 2. 메인 컨셉

SlackBot이 Daily_Log 채널에서 상주하고 있다가, 메세지가 올라오면 이를 바탕으로 트렐로 카드를 생성/멤버할당/카드이동/카드삭제를 진행합니다.

![개요도](https://user-images.githubusercontent.com/13328380/46663986-9660f800-cbfa-11e8-98a4-e2ba704c30c0.png)
    
![사용자 시나리오](https://user-images.githubusercontent.com/13328380/46664034-bb556b00-cbfa-11e8-9fc5-e3370962a9a0.png)

## 3. 기술 스택