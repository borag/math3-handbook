---
title: Doğru üzerindeki ve bir noktanın çevresindeki açılar
source: content/S7-shapes-area-and-volume/02-measuring-angles/04-prot-angles-on-a-line.md
source_hash: "eb7f6ef7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bazen bir açıyı açıölçersiz bulabilirsiniz. Bildiğiniz açıları kullanır, toplar ya da çıkarırsınız. Bu kısımda size yardım eden üç bilgi bulacaksınız.

## Bir doğru üzerindeki açılar

@fig:prot-on-a-line içindeki (a) resmine bakın. Bir ışın, bir doğrunun bir noktasından başlar. Işın, doğru açıyı $50^\circ$ ve $130^\circ$ olan iki açıya böler. İkisi birlikte $50 + 130 = 180$ derece eder.

::: figure fig:prot-on-a-line {fig=s7-prot-on-a-line width=1}
(a) Bir doğrunun bir noktasından çıkan tek ışın iki açı oluşturur ve $50^\circ + 130^\circ = 180^\circ$ olur. (b) İki ışın üç açı oluşturur: $40^\circ$, $75^\circ$ ve bilinmeyen bir açı.
:::

::: proposition prop:prot-on-a-line (Bir doğru üzerindeki açılar)
Bir doğrunun bir noktasından, hepsi aynı tarafta olmak üzere birkaç ışın çıkıyor. Işınlar arasındaki açılar doğru açıyı doldurur. O zaman bu açıların toplamı $180^\circ$ olur.
:::

::: proof (Neden işe yarar)
Açılar doğru açıyı boşluk ve çakışma olmadan doldurur. Bu yüzden birlikte doğru açıyla aynı dönüşü oluştururlar. Doğru açı yarım dönüştür ve yarım dönüş $180^\circ$ eder.
:::

::: example ex:prot-third-angle (Bir doğru üzerindeki üçüncü açı)
@fig:prot-on-a-line içindeki (b) resminde üç açıdan ikisi $40^\circ$ ve $75^\circ$'dir. İkisi birlikte $40 + 75 = 115$ derece eder. Üç açı $180^\circ$ ettiği için üçüncü açı $180 - 115 = 65$ derecedir. Açıölçerle kontrol edin: siz de $65^\circ$ okursunuz.
:::

## Bir noktanın çevresindeki açılar

Şimdi @fig:prot-around içindeki gibi, bir noktadan her yöne birkaç ışın çizin. Işınlar arasındaki açılar noktanın çevresini tamamen dolaşır.

::: figure fig:prot-around {fig=s7-prot-around width=0.55}
Bir noktadan çıkan dört ışın dört açı oluşturur: $100^\circ$, $70^\circ$, $80^\circ$ ve bilinmeyen bir açı.
:::

::: proposition prop:prot-around-point (Bir noktanın çevresindeki açılar)
Bir noktadan birkaç ışın çıkıyor. Işınlar arasındaki açılar, birbiri ardına, noktanın çevresinde bir kez tam dolaşır. O zaman bu açıların toplamı $360^\circ$ olur.
:::

::: proof (Neden işe yarar)
Açılar tam dönüşü boşluk ve çakışma olmadan doldurur. Tam dönüş $360^\circ$ eder.
:::

::: example ex:prot-around (Dördüncü açı)
@fig:prot-around içinde üç açı $100^\circ$, $70^\circ$ ve $80^\circ$'dir. Toplamları $100 + 70 + 80 = 250$ derece eder. Bu yüzden dördüncü açı $360 - 250 = 110$ derecedir. Bu açı geniş açıdır ve resimde de geniş görünür, yani cevap mantıklıdır.
:::

::: pitfall pit:prot-180-or-360 (180 mi, 360 mı?)
Eren, bir noktanın çevresindeki açılar için 180 kullanıyor ve dördüncü açıyı $180 - 250$ buluyor, bu da 0'dan küçüktür. Önce şunu sorun: açılar yarım dönüşü mü dolduruyor, tam dönüşü mü? Bir doğrunun bir tarafındaki açılar yarım dönüşü doldurur, yani $180^\circ$. Bir noktanın çevresini tamamen saran açılar tam dönüşü doldurur, yani $360^\circ$.
:::

## Ters açılar

Bir makası açın. İki bıçak iki doğru gibi kesişir ve vidanın çevresinde dört açı oluşturur. @fig:prot-opposite kesişen iki doğruyu gösteriyor. a ve c açıları karşı karşıyadır. b ve d açıları da öyle. Böyle karşı karşıya duran iki açıya ters açılar denir.

::: figure fig:prot-opposite {fig=s7-prot-opposite width=0.6}
İki doğru kesişir ve a, b, c ve d açılarını oluşturur. a açısı c ile, b açısı d ile karşı karşıyadır.
:::

::: proposition prop:prot-opposite (Ters açılar eşittir)
İki doğru bir noktada kesişiyor. O zaman ters açılar eşittir: $a = c$ ve $b = d$.
:::

::: proof (Neden işe yarar)
a ve b açıları bir doğru üzerinde yan yana durur, bu yüzden $a + b = 180^\circ$ olur. b ve c açıları öbür doğru üzerinde yan yana durur, bu yüzden $b + c = 180^\circ$ olur. Demek ki a da c de, b'yi $180^\circ$'ye tamamlayan açıdır. İkisi de $180^\circ - b$ olduğu için $a = c$ olur. Aynı biçimde $b$ ile $d$'nin ikisi de $180^\circ - c$ olduğu için $b = d$ olur.
:::

::: example ex:prot-scissors (Makas)
Canan makasını, bıçaklar $40^\circ$ açı yapacak şekilde açıyor. O zaman sapların arasındaki ters açı da $40^\circ$ olur. Öbür iki açının her biri $180 - 40 = 140$ derecedir. Kontrol edin: $40 + 140 + 40 + 140 = 360$, bir noktanın çevresindeki açıların olması gerektiği gibi.
:::

::: check chk:prot-line
1. İki açı bir doğru üzerinde yan yana duruyor. Biri $72^\circ$. Öbürü kaç derecedir?
2. Bir noktanın çevresindeki üç açı $90^\circ$, $90^\circ$ ve $135^\circ$. Dördüncü açı kaç derecedir?
3. İki doğru kesişiyor. Dört açıdan biri $25^\circ$. Öbür üçü kaç derecedir?
:::
