**⚠️ Основная проблема заключается в том, что [мод Extended Clouds конфиклует с модом Sodium Extra](https://github.com/FlashyReese/sodium-extra-fabric/issues/229).**
### Чтобы исправить это, следуйте приведенной ниже инструкции.
1. Перейдите в корневую папку `.minecraft`, после чего откройте папку `config`.
2. Откройте файл `sodium-extra.properties`.
3. Добавьте строку `mixin.cloud=false`.
4. Сохраните файл, после чего закройте его.

![image](https://user-images.githubusercontent.com/60795989/189634732-33c0ba04-4e25-4433-8f90-0ca0e0c4377c.png)
