---
title: Her polinomun bir kökü vardır
source: content/S23-vectors-and-complex-numbers/11-every-polynomial/index.md
source_hash: "54c7ce46"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$y = x^3 - x + 1$ fonksiyonunun gerçek grafiği $x$ eksenini bir kez keser, bu yüzden $x^3 - x + 1 = 0$ denkleminin tek bir gerçek çözümü vardır. Karmaşık sayılar üzerinde üç çözümü vardır (@fig:fta-opening). Bu bölüm, bu sayının bir rastlantı olmadığını gösterir: kökleri katlılıklarıyla sayarsak, $n$. dereceden bir polinomun $n$ karmaşık kökü vardır.

::: figure fig:fta-opening {fig=s23-fta-opening width=0.95}
(a) $y = x^3 - x + 1$ grafiği $x$ eksenini $-1.32$ yakınındaki tek bir noktada keser. (b) Karmaşık düzlemde polinomun üç kökü vardır: gerçek kök ve $0.66 \pm 0.56\,i$ yakınındaki iki eşlenik kök.
:::

Bölüm 10, $z^n = w$ denklemini çözdü ve $n$ çözüm buldu. Cebirin temel teoremi, karmaşık katsayılı ve derecesi en az 1 olan her polinom denkleminin $\mathbb{C}$ içinde bir çözümü olduğunu söyler. Bu bölümde “her polinom” derken derecesi en az 1 olan polinomları kastediyoruz. Demek ki polinom denklemleri için gereken son sayılar karmaşık sayılardır. Çarpan teoremi ile birlikte polinom, $1$. dereceden $n$ çarpana ayrılır ve katsayılar köklerin toplamları ve çarpımları olur.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

1. çarpan teoremini kullanarak bir polinomun köklerinden çarpanlarını, çarpanlarından köklerini bulmak;
2. cebirin temel teoremini ifade etmek ve bir polinomu $1$. dereceden çarpanların çarpımı olarak yazmak;
3. eşlenik kökleri kullanarak gerçek katsayılı bir polinomu $1$. ve $2$. dereceden gerçek çarpanlara ayırmak;
4. dolanım sayılarıyla her polinomun neden bir kökü olduğunu açıklamak ve ispatın hangi adımlarının sonraki ciltleri gerektirdiğini söylemek;
5. kökleri bulmadan köklerin toplamlarını ve çarpımlarını hesaplamak için Vieta formüllerini kullanmak.

## Başlamadan önce

Bölüm 6-10'u bilmeniz gerekir: karmaşık sayılarda aritmetik, [[complex-conjugate|eşlenik]], [[modulus|modül]] ve $|u + v| \le |u| + |v|$ üçgen eşitsizliği, [[argument|argüman]], [[polar-form|kutupsal biçim]], [[de-moivre-formula|De Moivre formülü]] ve Bölüm 10'daki $n$. dereceden kökler. Önceki ciltlerden gerçek katsayılı polinomları, kök formülünü ve ikinci dereceden bir denklemin köklerinin toplamını ve çarpımını bilmeniz gerekir.

::: note {for=teachers}
Kısım 1 çarpan teoremini $\mathbb{C}$ üzerinde tek bir özdeşlikle ispatlar, bu yüzden polinom bölmesine gerek kalmaz. Kısım 2 temel teoremi ifade eder ve sonuçlarını çıkarır. Kısım 3, dolanım sayısıyla yapılan ispatı verir ve ispatın iki eksiğini @rem:fta-gaps açıklamasında açıkça söyler. Bu kısmı atlamayın: @fig:fta-winding içindeki resimler teoremin doğruluğuna inanmanın nedenidir. Kısım 4 köklerin toplamını ve çarpımını bütün derecelere genişletir. Sık görülen bir hata, bir çarpanın işaretini yanlış almaktır (@pit:fta-factor-sign). Bir başkası, katsayıları gerçek olmayan bir polinom için eşlenik kökleri kullanmaktır (@pit:fta-real-coefficients).
:::
