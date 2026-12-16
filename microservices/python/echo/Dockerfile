FROM python:3.15@sha256:d7b6a37ac99f6b70421289ab39653d5afa3442dbf8da38fe9da1faed005561d8

WORKDIR /python-docker

COPY requirements.txt requirements.txt
RUN pip3 install -r requirements.txt

COPY . .

CMD [ "python3", "-m" , "flask", "run", "--host=0.0.0.0"]