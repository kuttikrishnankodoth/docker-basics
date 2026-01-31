FROM python:3.11-slim

WORKDIR /app

COPY requirement.txt .

RUN pip install --no-cache-dir -r requirement.txt

COPY app.py .

EXPOSE 5000

ENV FLASK_APP=app.py

CMD [ "python", "app.py" ]
