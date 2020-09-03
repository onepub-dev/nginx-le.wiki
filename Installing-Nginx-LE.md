#Nginx-LE cli tooling

The Ngninx-LE cli tooling is an optional set of tools to help you manage your Nginx-LE container.

If you don't want to use the cli tooling you can work directly with the Docker container.

The Nginx-LE cli tooling is based on dart and is cross platform.

1) install docker
[Get Docker](https://docs.docker.com/get-docker/)

2) install dart
[Dart Install Guide](https://dart.dev/get-dart)

3) install nginx-le

Note: after installing dart you will need to restart your terminal to get the PATH changes made by the dart installation.

```bash
pub global activate nginx_le
```