# 순서
1. 채널생성
1. Slack App 생성 및 Workspace 선택
1. Incomming webhook 설정
1. 생성된 Webhook channel에 추가
1. Slack에 Noti되는지 확인

## 채널생성
### Step-1
![Slack 채널생성시작](https://github.com/slack-eblee73/noti_webhook/raw/main/images/createChannel.jpg)
### Step-2
![Slack Private 채널생성](https://github.com/slack-eblee73/noti_webhook/raw/main/images/createChannel2.jpg)
### Step-3
![사용자추가](https://github.com/slack-eblee73/noti_webhook/raw/main/images/createChannel3.jpg)
<br>Skip하여 처리해도 무방함. (상용의 경우 서비스 및 관리 email 등록필요)
<br><br>

## Slack App 생성 및 Workspace 선택
https://api.slack.com/apps로 이동하여 App 생성 <br>
### Step-1
![SlackApp생성-1](https://github.com/slack-eblee73/noti_webhook/raw/main/images/createSlackApp1.jpg)
### Step-2
![SlackApp생성-2](https://github.com/slack-eblee73/noti_webhook/raw/main/images/createSlackApp2.jpg)
### Step-3
![SlackApp생성-3](https://github.com/slack-eblee73/noti_webhook/raw/main/images/createSlackApp3.jpg)
<br/><br/>

## Incomming webhook 설정
### Step-1
![Incomming webhook 설정-1](https://github.com/slack-eblee73/noti_webhook/raw/main/images/incomminWebhook1.jpg)
<br/><br/>

### Step-2
아래 off를 On으로 수정 <br/>
![Incomming webhook 설정-2](https://github.com/slack-eblee73/noti_webhook/raw/main/images/incomminWebhook2.jpg)


## 생성된 Webhook channel에 추가
### Step-1
![channel에 추가-1](https://github.com/slack-eblee73/noti_webhook/raw/main/images/addWebhookIntoChannel_1.jpg)
### Step-2
![channel에 추가-2](https://github.com/slack-eblee73/noti_webhook/raw/main/images/addWebhookIntoChannel_2.jpg)


## Slack에 Noti되는지 확인
sample curl request로 slack에 noti되는지 확인한다. <br>
curl -X POST -H 'Content-type: application/json' --data '{"text":"Hello, World!"}' https://hooks.slack.com/services/T017YSKCW9E/B02AGL47449/Duwf..........
<br>
![channel에 noti](https://github.com/slack-eblee73/noti_webhook/raw/main/images/confirmNoti.jpg)


