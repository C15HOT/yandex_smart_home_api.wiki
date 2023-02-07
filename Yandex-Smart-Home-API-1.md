Welcome to the yandex_smart_home_api wiki!

# Project structure
![](https://github.com/C15HOT/yandex_smart_home_api/blob/master/docs/images/project_structure.png)

## Getting started

### Prerequisites

Before you start, you need to register your application with the [yandex authentication system](https://oauth.yandex.ru)

After that, using the received token, following
the [instruction](https://yandex.ru/dev/id/doc/dg/oauth/concepts/about.html), you need to get the client_token to work
with the API

### Installation

  ```sh
  git clone https://github.com/C15HOT/yandex_smart_home_api
  ```

### Usage

Use class [YandexApi](https://github.com/C15HOT/yandex_smart_home_api/wiki/YandexApi-class-description) to manage smart devices 

Use class [YandexSessionAsync or YandexSession](https://github.com/C15HOT/yandex_smart_home_api/wiki/YandexSessionAsync-class-description) to manage smart speakers