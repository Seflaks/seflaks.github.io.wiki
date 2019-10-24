Ro:  
мои алиасы:  

alias gcm='git checkout master'  
alias gcb='git checkout -b ' # Example: gcb my-new-branch  
alias gs='git status'  
alias gal='git add --all .'  
alias gdd='git diff HEAD'  
alias cm='git commit -m' # Example: cm "Initial commit"  
alias gc='git checkout' # Example: gc branch-name  
alias gpp='BRANCH_NAME=$(git rev-parse --abbrev-ref HEAD); git push origin $BRANCH_NAME:$BRANCH_NAME' # git push current branch  

юзаю только их 🙂 для push'a - последний. Пушает текущую ветку. Обычный воркфлоу такой:  

gcm # переключаемся на мастер  
git pull # качаем последнюю версию мастера  
gcb 123-my-feature # делаем новый бранч, где 123 - номер истории  
... делаем изменения кода ...  
gal # добавляем все  
gdd # смотрим diff  
cm "Add something" # коммитим  
gpp # пушим  