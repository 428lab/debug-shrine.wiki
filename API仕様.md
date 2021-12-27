# Cloud Functions for Firebase
## API

| path | description |  param  | response | permission |
| ---- | ---- | ---- | ---- | ---- |
| /status | github activityから取得したユーザーのパラメータをJSONで返却 |  user:githubのuser id  | {"user":"ShinoharaTa","points":302,"hp":90,"power":98,"intelligence":6,"defence":6,"agility":102,"total":302,"level":13} | allUsers |
| /register | ユーザーのGitHub情報を登録する | github_id, display_name, screen_name, image_path |成功時:`{"status":"success"}`, 失敗時(データタ不足時):`{"status":faild"}` | ? |