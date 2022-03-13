# PlantUML
## 拡張
### https://dev.classmethod.jp/articles/chrome-extension-plantuml-in-github-markdown/
* Markdown中のコードブロックで、langをumlに指定してください。コードブロックの内容は、必ず @start から始めて下さい。（まぁPlantUMLなので、必ず@startから始まるはずです）


```uml
@startuml
Alice -> Bob: Authentication Request
Bob --> Alice: Authentication Response

Alice -> Bob: Another authentication Request
Alice <-- Bob: another authentication Response
@enduml
```


@startuml
title シーケンス図
アリス -> ボブ: リクエスト
ボブ --> アリス: レスポンス
@enduml