1. 터미널 실행

2. homebrew 설치 

    `/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"`

3. homebrew 업데이트

    `brew update`

4. postgreSQL 설치

    `brew install postgreSQL`

5. 설치 완료후 postgreSQL 실행

   `brew services start postgresql `

6. postgreSQL 접속 (postgres 유저로 접속)

   `psql postgres`

7. postgres 유저 패스워드 변경

   `ALTER USER Postgres WITH PASSWORD 'new_password';`

