FROM python:3.11-alpine

WORKDIR /code

ENV FLASK_APP=app
ENV FLASK_RUN_HOST=0.0.0.0

COPY . /code

RUN pip install -r requirements.txt

EXPOSE 5000

CMD ["flask", "run"]