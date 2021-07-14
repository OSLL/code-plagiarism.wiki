## Заголовки запроса:

- 'Authorization': 'token <GitHub token>';

# Запросы:

1) Получение информации о репозитории:

'''
    https://api.github.com/repos/{owner}/{repo}
'''

2) Получение всех веток репозитория:

'''
    https://api.github.com/repos/{owner}/{repo}/branches
'''

3) Получение информации о ветке репозитория:

'''
    https://api.github.com/repos/{owner}/{repo}/branches/{branch_name}
'''

4) Получение информации о директории или файле:

'''
    https://api.github.com/repos/{owner}/{repo}/contents/{path}
'''

5) Получение списка файлов с исходным кодом

'''
    https://api.github.com/search/code
'''