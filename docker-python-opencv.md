### Пример Dockerfile c python


`#используем базовый образ`  
`FROM python:3.9`  
`#добавляем файл`  
`ADD main.py .`  
`#выполняем скрипт`  
`CMD ["python","./main.py"]`  

Для работы с opencv необходимо добавить соответствующие зависимости
### Пример Dockerfile c python и opencv 

`FROM python:3.9`  

`RUN apt-get update && apt-get install -y libsm6 libxext6 libxrender-dev`  

`RUN pip install opencv-python`  
`ADD main.py .`  
`CMD ["python","main.py"]`  


