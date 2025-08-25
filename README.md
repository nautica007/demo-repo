第一次，先cd到剛檔案資料夾!!!
git init
git add . 或是 git add 檔案名稱
git commit -m "init: first commit" 這只是說明
git branch -M main
git remote add origin https://github.com/nautica007/demo-repo.git
git push -u origin main 

後續上傳，只要
git add . # 加入所有變更 
git commit -m "your message" 
git push