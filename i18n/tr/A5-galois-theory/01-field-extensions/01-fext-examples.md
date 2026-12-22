---
title: Hesaplamak için dört cisim
source: content/A5-galois-theory/01-field-extensions/01-fext-examples.md
source_hash: "d55ecfcc"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Okul cebirinden bir problem: $1/(1 + \sqrt 2 + \sqrt 3)$ ifadesini paydasında kök kalmayacak biçimde yazın. Tek bir eşlenik bütün kökleri temizlemez ama art arda iki eşlenik temizler. Önce pay ve paydayı $1 + \sqrt 2 - \sqrt 3$ ile çarpın. Payda $(1 + \sqrt 2)^2 - 3 = 2\sqrt 2$ olur, bu yüzden
$$ \frac{1}{1 + \sqrt 2 + \sqrt 3} = \frac{1 + \sqrt 2 - \sqrt 3}{2\sqrt 2} = \frac{\sqrt 2 + 2 - \sqrt 6}{4} . $$ {#eq:fext-rationalize}
Cevap; $1$, $\sqrt 2$, $\sqrt 3$ ve $\sqrt 6$ sayılarının rasyonel katsayılı bir birleşimidir. Bu kısım, böyle bir cevabın neden her zaman var olduğunu gösterir. Her biri rasyonel sayılardan ya da $\mathbb{F}_2$'den bir ya da iki yeni elemanla kurulan dört cisim inceler ve her birinde elle hesap yapar.

## Q(√2) cismi

A2, $a, b \in \mathbb{Q}$ olmak üzere $a + b\sqrt 2$ biçimindeki gerçek sayıların $\mathbb{Q}(\sqrt 2)$ adlı bir cisim oluşturduğunu gösterdi (A2, @ex:fld-q-sqrt2). Toplamlar ve çarpımlar kümenin içinde kalır:
$$ (a + b\sqrt 2)(c + d\sqrt 2) = (ac + 2bd) + (ad + bc)\sqrt 2 , $$
ve $a - b\sqrt 2$ eşleniği tersi verir:
$$ \frac{1}{a + b\sqrt 2} = \frac{a - b\sqrt 2}{a^2 - 2b^2} . $$
$\sqrt 2$ irrasyonel olduğu için $a^2 - 2b^2$ paydası yalnızca $a = b = 0$ iken sıfırdır. Örneğin $9 - 8 = 1$ olduğundan $1/(3 + 2\sqrt 2) = 3 - 2\sqrt 2$ olur. Her elemanın böyle yalnızca tek bir yazılışı vardır: $b \neq 0$ iken $a + b\sqrt 2 = 0$ olsaydı $\sqrt 2 = -a/b$ rasyonel olurdu. Demek ki $1$ ve $\sqrt 2$, $\mathbb{Q}(\sqrt 2)$ cisminin $\mathbb{Q}$ üzerinde bir tabanıdır ve @fig:fext-opening içindeki ızgara bu tabanın bir resmidir. $a^2 - 2b^2$ sayısı, $a + b\sqrt 2$'nin, A4'ün $\mathbb{Z}[\sqrt 2]$ için kullandığı normudur (A4, @sec:idom-quadratic). @sec:fext-compute bu bölümdeki her cisme bir norm verir.

## Q(√2, √3) cismi

Şimdi $\sqrt 3$'ü ekleyin.
$$ a + b\sqrt 2 + c\sqrt 3 + d\sqrt 6, \qquad a, b, c, d \in \mathbb{Q}, $$
biçimindeki sayıların $\mathbb{Q}(\sqrt 2, \sqrt 3)$ kümesi toplamlar altında kapalıdır. Çarpımlar altında da kapalıdır; bunun için $\sqrt 2 \cdot \sqrt 3 = \sqrt 6$, $\sqrt 2 \cdot \sqrt 6 = 2\sqrt 3$, $\sqrt 3 \cdot \sqrt 6 = 3\sqrt 2$ tablosu ile $2$, $3$ ve $6$ kareleri yeter. @eq:fext-rationalize cevabı, $1 + \sqrt 2 + \sqrt 3$ elemanının tersinin kümenin içinde olduğunu söyler. @ex:fext-inverse-sqrt23, sıfırdan farklı her elemanın tersinin kümede olduğunu gösterir.

::: example ex:fext-inverse-sqrt23 (İki adımda tersler)
Bir elemanı, $\mathbb{Q}(\sqrt 2)$ içinde $u = a + b\sqrt 2$ ve $v = c + d\sqrt 2$ olmak üzere $u + v\sqrt 3$ biçiminde yazın. O zaman
$$ (u + v\sqrt 3)(u - v\sqrt 3) = u^2 - 3v^2 , $$
bu sayı $\mathbb{Q}(\sqrt 2)$ içindedir ve $u^2 - 3v^2$ sayısının tersi yukarıdaki $\mathbb{Q}(\sqrt 2)$ formülünden gelir. Bu, $u^2 - 3v^2 \neq 0$ olduğunda işler. $v \neq 0$ iken $u^2 = 3v^2$ olsaydı $\sqrt 3 = \pm u/v$ sayısı $\mathbb{Q}(\sqrt 2)$ içinde olurdu ve A2 bunun doğru olmadığını gösterdi (A2, @ex:fld-tower-sqrt2-sqrt3). Gerçekten de $(a + b\sqrt 2)^2 = 3$ eşitliğinden $2ab = 0$ ve $a^2 + 2b^2 = 3$ çıkar, bu yüzden $3$ ya da $6$ bir rasyonel sayının karesi olurdu. $1 + \sqrt 2 + \sqrt 3$ için $u = 1 + \sqrt 2$ ve $v = 1$ olduğundan $u^2 - 3v^2 = 2\sqrt 2$ bulunur. Bu, @eq:fext-rationalize ifadesinin paydasıdır.
:::

Demek ki $\sqrt 3$, $\mathbb{Q}(\sqrt 2)$ üzerinde yenidir ve $1$, $\sqrt 2$, $\sqrt 3$, $\sqrt 6$ dört sayısı, $\mathbb{Q}(\sqrt 2, \sqrt 3)$ cisminin $\mathbb{Q}$ üzerinde bir tabanıdır: sıfır olan bir $u + v\sqrt 3$ birleşiminde $v = 0$ olmalıdır (yoksa $\sqrt 3 = -u/v$ olurdu) ve o zaman $u = 0$ olur. Cisim, $\mathbb{Q}$ üzerinde boyutu 4 olan bir uzaydır ve $\mathbb{Q}(\sqrt 2)$ üzerinde boyutu 2 olan bir uzaydır.

## Q(∛2) cismi

$\theta = \sqrt[3]{2}$, 2'nin gerçek küpkökü olsun ve $\mathbb{Q}(\theta)$, $a$, $b$, $c$ rasyonel olmak üzere $a + b\theta + c\theta^2$ biçimindeki sayıların kümesi olsun. Çarpımlar $\theta^3 = 2$ eşitliğinden çıkar:
$$ \theta \cdot \theta^2 = 2, \qquad \theta^2 \cdot \theta^2 = 2\theta . $$
Tersler için bir eşlenikten fazlası gerekir. $1 + \theta + \theta^2$ elemanının tersini bulmak için $(\theta - 1)(\theta^2 + \theta + 1) = \theta^3 - 1 = 1$ özdeşliğini hatırlayın. Böylece
$$ \frac{1}{1 + \sqrt[3]{2} + \sqrt[3]{4}} = \sqrt[3]{2} - 1 . $$ {#eq:fext-cbrt-inverse}
Genel olarak tahmin edilecek bir çarpan yoktur ve @sec:fext-compute tersi genişletilmiş Öklid algoritmasıyla bulur. $1$, $\theta$, $\theta^2$ sayıları $\mathbb{Q}$ üzerinde bir tabandır. $(a, b, c) \neq 0$ iken $a + b\theta + c\theta^2 = 0$ olsaydı $\theta$, $\mathbb{Q}$ üzerinde derecesi en çok 2 olan bir polinomun kökü olurdu ve @ex:fext-cbrt2-degree bunun doğru olmadığını gösterir. $\mathbb{Q}(\theta)$ cisminin $\mathbb{Q}$ üzerindeki derecesi 3'tür ve cisim $\mathbb{R}$ içinde yer alır. $\omega$ aşağıda tanımlanan sayı olmak üzere, 2'nin diğer iki küpkökü $\omega\theta$ ve $\omega^2\theta$'dır (@fig:fext-cube-roots) ve bunlar gerçek değildir. Bu yüzden $\mathbb{Q}(\theta)$ içinde değildirler.

::: figure fig:fext-cube-roots {fig=a5-fext-cube-roots width=0.6}
2'nin üç küpkökü karmaşık düzlemde, yarıçapı $\sqrt[3]{2}$ olan çember üzerinde bir eşkenar üçgenin köşelerindedir. Yalnızca $\theta = \sqrt[3]{2}$ gerçektir. $\mathbb{Q}(\theta)$ cismi $\mathbb{R}$ içinde yer alır, bu yüzden üçü de aynı $x^3 - 2$ polinomunun kökü olsa da $\omega\theta$ ve $\omega^2\theta$ bu cismin içinde değildir.
:::

## Q(i) ve Q(ω) cisimleri

Gauss rasyonelleri $\mathbb{Q}(i) = \{a + bi : a, b \in \mathbb{Q}\}$, gerçek ve sanal kısımları rasyonel olan karmaşık sayılardır. Bunlar bir cisim oluşturur ve $1/(a + bi) = (a - bi)/(a^2 + b^2)$ olur.

$\omega = (-1 + \sqrt{-3})/2 = e^{2\pi i/3}$, $x^2 + x + 1$ polinomunun bir kökü olsun; böylece $\omega^2 = -1 - \omega$ ve $\omega^3 = 1$ olur. $a + b\omega$ biçimindeki sayıların $\mathbb{Q}(\omega)$ kümesi çarpımlar altında kapalıdır:
$$ (a + b\omega)(c + d\omega) = ac + (ad + bc)\omega + bd\omega^2 = (ac - bd) + (ad + bc - bd)\omega . $$
$a + b\omega$ sayısının eşleniği $a + b\omega^2 = (a - b) - b\omega$ ve $(a + b\omega)(a + b\omega^2) = a^2 - ab + b^2$ olur; bu sayı $a = b = 0$ olmadıkça pozitiftir. Demek ki $\mathbb{Q}(\omega)$ bir cisimdir. $\sqrt{-3} = 2\omega + 1$ olduğundan bu cisim $\mathbb{Q}(\sqrt{-3})$ cismidir. $i$ ve $\omega$ birim kökleri, bütün birim köklerin cisimlerini kuran Bölüm 7'de yeniden karşımıza çıkar.

## Dört elemanlı cisim

Dördüncü cisim sonludur. $\mathbb{F}_4 = \mathbb{F}_2[x]/(x^2 + x + 1)$ olsun ve $\alpha$, $x$'in sınıfı olsun (A4, @ex:rquo-f4). Elemanları $0$, $1$, $\alpha$ ve $\alpha + 1$'dir ve tek başına $\alpha^2 = \alpha + 1$ kuralı bütün çarpımları verir. @fig:fext-f4 iki tabloyu gösteriyor. Burada $1 + 1 = 0$ olduğundan $\mathbb{F}_4$ cisminin karakteristiği 2'dir. $1$, $\alpha$ tabanı onu $\mathbb{F}_2$ üzerinde boyutu 2 olan bir uzay yapar ve bu yüzden $2^2 = 4$ elemanı vardır. $\alpha$'nın kuvvetleri sıfırdan farklı üç elemanın hepsini dolaşır: $\alpha$, $\alpha^2 = \alpha + 1$, $\alpha^3 = 1$.

::: figure fig:fext-f4 {fig=a5-fext-f4 width=0.95}
$\mathbb{F}_4$ cismi. Solda ve ortada: toplama ve çarpma tabloları; her hücre içindeki elemana göre gölgelenmiştir. Sağda: bir çember üzerinde sıfırdan farklı üç eleman; her ok $\alpha$ ile bir çarpımdır. $\alpha^3 = 1$ olduğundan oklar üç adımdan sonra kapanır. Demek ki sıfırdan farklı elemanlar mertebesi 3 olan devirli bir grup oluşturur.
:::

## Dört cismin ortak yanı

Dört cismin her biri, burada $\mathbb{Q}$ ya da $\mathbb{F}_2$ olan daha küçük bir $K$ cisminden bir ya da iki yeni elemanla kurulmuştur. Her biri $K$ üzerinde sonlu boyutlu bir vektör uzayıdır ve tabanı yeni elemanların kuvvetlerinin çarpımlarından oluşur. Her birinde çarpımı $K$ üzerinde bir polinom verir: $x^2 - 2$ ve $x^2 - 3$, $x^3 - 2$, $x^2 + 1$, $x^2 + x + 1$. Her birinde terse ulaşmak için bir hesap gerekir: bir eşlenik, $\theta^3 - 1$ ifadesinin bir çarpanı ya da bir tablo. Bölümün geri kalanı bu üç olguyu herhangi bir cisim için kesinleştirir.

::: check chk:fext-examples
1. $1/(1 - \sqrt 2)$ sayısını $a + b\sqrt 2$ biçiminde yazın.
2. $\mathbb{Q}(\sqrt 2, \sqrt 3)$ içinde $(\sqrt 2 + \sqrt 3)^2$ ve $(\sqrt 2 + \sqrt 6)\sqrt 3$ değerlerini $1$, $\sqrt 2$, $\sqrt 3$, $\sqrt 6$ tabanında hesaplayın.
3. $\mathbb{Q}(\sqrt[3]{2})$ içinde $(1 + \sqrt[3]{2})^3$ değerini $1$, $\sqrt[3]{2}$, $\sqrt[3]{4}$ tabanında hesaplayın.
4. $\mathbb{F}_4$ içinde $(\alpha + 1)^2$ değerini ve $\alpha$'nın tersini hesaplayın.
:::
