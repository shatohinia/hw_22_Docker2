FROM python:3.9-slim
WORKDIR /app
# Устанавливаем Flask прямо здесь, так как нет файла requirements.txt
RUN pip install flask
EXPOSE 5000
# Копируем наш скрипт внутрь контейнера
COPY app.py .
# Запускаем приложение
CMD ["python", "app.py"]
