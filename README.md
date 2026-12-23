# Домашнее задание к занятию «Организация сети»
Выполнил: Береснев Игорь Андреевич

---

### Задание 1. Yandex Cloud 

1. Создать пустую VPC. Выбрать зону.
2. Публичная подсеть.

 - Создать в VPC subnet с названием public, сетью 192.168.10.0/24.
 - Создать в этой подсети NAT-инстанс, присвоив ему адрес 192.168.10.254. В качестве image_id использовать fd80mrhj8fl2oe87o4e1.
 - Создать в этой публичной подсети виртуалку с публичным IP, подключиться к ней и убедиться, что есть доступ к интернету.
3. Приватная подсеть.
 - Создать в VPC subnet с названием private, сетью 192.168.20.0/24.
 - Создать route table. Добавить статический маршрут, направляющий весь исходящий трафик private сети в NAT-инстанс.
 - Создать в этой приватной подсети виртуалку с внутренним IP, подключиться к ней через виртуалку, созданную ранее, и убедиться, что есть доступ к интернету.

Resource Terraform для Yandex Cloud:

- [VPC subnet](https://registry.terraform.io/providers/yandex-cloud/yandex/latest/docs/resources/vpc_subnet).
- [Route table](https://registry.terraform.io/providers/yandex-cloud/yandex/latest/docs/resources/vpc_route_table).
- [Compute Instance](https://registry.terraform.io/providers/yandex-cloud/yandex/latest/docs/resources/compute_instance).

### Скриншот ВМ

![vm](screenshots/vm.png)

### Скриншот Сеть NAT-инстанса

![nat_1](screenshots/nat_1.png)

### Скриншот Сеть приватной ВМ

![private](screenshots/private.png)

### Скриншот Таблица маршрутов и привязка

![table](screenshots/table.png)

### Скриншот Проверка доступа в интернет с NAT-инстанса

![nat_2](screenshots/nat_2.png)

### Скриншот Проверка выхода в интернет с приватной ВМ через NAT-инстанс

![nat_3](screenshots/nat_3.png)
