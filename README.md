# Robofutbol Robotu

Arduino ve L298N motor sürücü ile telefondan Bluetooth ile kontrol edilen robofutbol robotu.

## Gerekenler

- Arduino (Uno veya Nano)
- L298N motor sürücü
- HC-05 veya HC-06 Bluetooth modülü
- DC motorlar, şasi ve pil
- Bluetooth robot kontrol uygulaması

## Bağlantılar

| Arduino | Bağlanacağı yer |
|---|---|
| 5 | L298N IN3 |
| 6 | L298N IN1 |
| 10 | L298N IN2 |
| 9 | L298N IN4 |
| 0 (RX) | Bluetooth TXD |
| 1 (TX) | Bluetooth RXD (gerilim bölücü ile) |
| GND | L298N ve Bluetooth GND (ortak toprak) |

Kod ENA ve ENB pinlerini sürmez, bu yüzden L298N üzerindeki ENA/ENB jumper'ları takılı olmalıdır.

## Yükleme

1. Bluetooth modülünün RX/TX kablolarını sökün.
2. `robofutbol.ino` dosyasını yükleyin.
3. Kabloları geri takın.

Seri haberleşme hızı 9600 baud'dur.

## Komutlar

| Komut | Hareket |
|---|---|
| F | İleri |
| B | Geri |
| L | Sol |
| R | Sağ |
| G | İleri sol |
| I | İleri sağ |
| H | Geri sol |
| J | Geri sağ |
| S | Dur |
| 0, 1, 2, 3, 4 | Hız: 0, 100, 180, 200, 255 |

Yeni hız, bir sonraki yön komutunda motorlara uygulanır.

## Dikkat

- Bluetooth bağlantısı koparsa robot son komutu uygulamaya devam eder.
- Robot yanlış yöne gidiyorsa ilgili motorun iki kablosunun yerini değiştirin.
- İlk denemeyi tekerlekler havadayken yapın.
