# Ссылки
- dino &mdash; https://github.com/sachaMorin/dino/blob/main/dt_segmentation/run_experiment.py
- инструкция по использованию labelme  &mdash; https://github.com/labelmeai/labelme/tree/main/examples/instance_segmentation

# Зависимости
## Pyenv
Для почти корректной установки dino необходимо использовать старую версию python. Наиболее простой способ это сделать  &mdash; использовать утилиту [pyenv](https://github.com/pyenv/pyenv).
### Установка
> Гайд по установке на Ubuntu взят из документации в README репозитория pyenv, корректнось я не проверял.

Для установки воспользуйтесь автоматическим установщиком:
```sh
curl https://pyenv.run | bash
```

Добавьте pyenv в PATH:
```sh
export PATH="$HOME/.pyenv/bin:$PATH"
```

Если вы хотите продолжить пользоваться утилитой pyenv не только для данной задачи, то советую просмотреть [гайд по настройке окружения для использования pyenv](https://github.com/pyenv/pyenv?tab=readme-ov-file#set-up-your-shell-environment-for-pyenv).

С помощью pyenv установите python 3.8:
```sh
pyenv install 3.8
```

## Настройка окружения для работы с dino
Перейдите в свободную директорию, в которой вы будете производить обработку датасета.

Проинициализируйте pyenv для текущей сессии терминала:
```sh
eval "$(pyenv init -)"
``` 

Для локальной папки прмените версию python 3.8:
```sh
pyenv local 3.8
```

Проверьте корректность смены версии python:
```sh
python --version
```

Результат вывода предыдущей команды должен оказаться следующим:
```
Python 3.8.19
```

Проинициализируйте виртуальное окружение python:
```sh
pyhton -m venv ./venv
```

Активируйте окружение:
```sh
source ./venv/bin/activate
```

Поздравляю, вы настроили окружение с python 3.8. Для использования данного окружения из других сессий терминала, перейдите в каталог, в котором вы настроили данное окружение, и используйте команду выше. Теперь ваше окружение готово к установке dino!!!

## Установка dino

Используя ранее настроеное окружение, запустите команду:
```sh
pip install --upgrade git+https://github.com/sachaMorin/dino.git
```

После выполнения данной команды, у вас будут корректно установелны все необходимые модули python, кроме opencv. Для корректной устаановки opencv используйте следующие команды:
```sh
pip uninstall opencv-python
pip install opencv-python==4.3.0.36
```

> [source](https://stackoverflow.com/questions/46449850/how-to-fix-the-error-qobjectmovetothread-in-opencv-in-python)

## Разметка и генерация набора данных
Подготовьте директорию с содержимым вашего набора данных и текстовый файл, содержащий метки.

Для запуска утилиты для разметки воспользуйтесь командой:
```
labelme <путь к папке с картинками из набора данных> --labels <путь к текстовому файлу с метками> --nodata
```

> Наборы данных и метки сейчас есть на ветке [duckietown_data](https://github.com/moevm/mse1h2024-cv-tasks/tree/duckietown_data)

Для генерации набора данных из размеченных картинок, склонируйте репозиторий [dino](https://github.com/sachaMorin/dino).

В директории dt_segmentation находится файл labelme2voc.py.  
Используйте данную команду для генерации датасета:
```sh
python labelme2voc.py <путь к папке с размечеными картинками> <путь к папке с результатом генерации> --labels <путь к текстовому файлу с метками>
```