# SchemUploader の使い方

建築をWorldEditのコマンドでschemファイルに保存し、Discordにアップロード/Discordからダウンロードできるプラグインです。
以下の手順を行うことででサーバー間で建築を移動できます！  

## schemファイル移動手順

### 1. schemファイル作成
まずは移動対象の建築を移動できるよう、schemファイルに保存します。  

1. WorldEdit権限を持った状態で建築を選択し `//copy` → `//schem save <名前>`をすることで建築をschemファイルに保存することができます。  
![schem保存方法](https://user-images.githubusercontent.com/16362824/230734228-220bd652-eea5-46a1-a2d1-404e35344495.gif)  
2. 保存したschemファイル一覧は `//schem list` で確認できます。  

### 2. schemアップロード方法
作成したschemファイルを以下のコマンドを用いてDiscordにアップロードします。  

1. `/schem_upload <名前>`でアップロードできます。  
![schemアップロード](https://user-images.githubusercontent.com/16362824/230734231-d66a3690-362b-4891-ba6f-a29663c20ccf.gif)  

### 3. schemダウンロード方法
Discordからサーバーへschemをダウンロードします。  

1. 移動先のサーバーにログインします  
2. まずは貼られている添付ファイルを右クリックし、「リンクをコピー」をクリックします。  
3. `/schem_download <名前> <URL>`でダウンロード完了です。  
![schemダウンロード](https://user-images.githubusercontent.com/16362824/230734234-6e869bd0-bc7f-43e1-9eec-9115fa80d405.gif)

### 4. schemファイルの設置
ダウンロードしたschemをWorldEditで設置します。

1. `//schem load <名前>` → `//paste`をすることで建築を設置できます。
