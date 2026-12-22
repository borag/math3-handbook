---
title: "Diyagramların sınıflandırılması"
source: content/A9-lie-algebras/09-dynkin-classification/05-dynk-classification-diagrams.md
source_hash: "b79cabfd"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kurallar geriye dört biçim bırakır: bir zincir, tek bir çift katlı ayrıtı olan bir zincir, iki köşesiyle birlikte üç katlı bir ayrıt ve üç kollu bir ağaç. Şimdi bunlardan hangilerinin mümkün olduğunu buluyoruz.

## Üç kollu ağaçlar

$p, q, r \geq 1$ tam sayıları için $T_{p,q,r}$, tekli ayrıtlardan oluşan ve ortak bir köşede buluşan üç kolu olan ağaç olsun. Kolların $p$, $q$ ve $r$ köşesi vardır ve ortak köşeyi her kolda sayarız. Demek ki $T_{p,q,r}$'nin $p + q + r - 2$ köşesi vardır. Üç sayıdan biri $1$ ise bu bir zincirdir. Değilse ortak köşe bir dallanma noktasıdır. @fig:dynk-tpqr içindeki resim $T_{5,3,2}$'yi ve bulacağımız koşulu gösterir.

::: figure fig:dynk-tpqr {fig=a9-dynk-tpqr width=1}
(a) $5$, $3$ ve $2$ köşeli kollarıyla $T_{5,3,2}$ ağacı; bu ağaç $E_8$'dir. (b) $T_{p,q,2}$ ağaçları için $p \geq q \geq 2$ olan $(p, q)$ ikilileri. Renkli bölge $1/p + 1/q + 1/2 > 1$'dir ve içindeki noktalar D ve E tiplerinin diyagramlarıdır. Eğri üzerindeki çemberler $(4, 4)$ ve $(6, 3)$'tür.
:::

## Teorem

::: theorem thm:dynk-diagrams (Bağlantılı Dynkin diyagramları) {lean="none: the classification of Dynkin diagrams; Mathlib does not have it in v4.36.0"}
İndirgenemez bir kök sisteminin her tabanının Dynkin diyagramı şu diyagramlardan biridir:
$$ A_n \ (n \geq 1), \quad B_n \ (n \geq 2), \quad C_n \ (n \geq 3), \quad D_n \ (n \geq 4), \quad E_6, \quad E_7, \quad E_8, \quad F_4, \quad G_2 $$
Bunlar @fig:dynk-opening içindeki diyagramlardır ve hiçbir ikisi aynı değildir.
:::

Kısım 9.6 bu diyagramların her birinin ortaya çıktığını gösterir. Demek ki bağlantılı Dynkin diyagramları tam olarak bu dokuz tiptir.

::: proof
$\Delta$, $n$ elemanlı bir taban olsun. $\Delta$'nın birim vektörleri kabul edilebilir bir $U$ kümesi oluşturur ve onun $\Gamma$ çizgesi Coxeter çizgesidir. @prop:dynk-connected gereğince $\Gamma$ bağlantılıdır. 1-4. adımlarda $\Gamma$'yı, 5. adımda okları buluruz.

*1. adım: üç katlı bir ayrıt.* $u$ ile $v$ üç ayrıtla birleştirilmişse, 4. kural gereğince başka hiçbir ayrıt $u$'ya ya da $v$'ye değmez. $\Gamma$ bağlantılı olduğundan $U = \{u, v\}$'dir. Bu, $G_2$'nin çizgesidir. Bundan sonra yalnızca tekli ve çift katlı ayrıtlar vardır.

*2. adım: en çok bir özel yer.* Çift katlı bir ayrıta ve üç komşusu olan bir köşeye özel yer deriz. 4. kural gereğince hiçbir köşenin üçten fazla komşusu yoktur ve üç komşusu olan bir köşedeki ayrıtlar teklidir. İki özel yer olduğunu varsayalım. Bunlardan ikisini ve $\Gamma$ içinde onları birleştiren bir yolu, yol olabildiğince kısa olacak biçimde seçin. Özel yerlerden biri çift katlı bir ayrıt ise yol, onun iki ucundan birinde başlar ve bu ayrıtı kullanmaz. Yolun üzerinde başka özel yer yoktur, dolayısıyla yolun bütün ayrıtları teklidir. Yolun yalnızca bir köşesi de olabilir.

5\. kurala göre yolu tek bir $v$ köşesine büzeriz. Yolun bir ucundaki çift katlı ayrıt, $v$'de iki ayrıt olur. En az iki köşesi olan bir yolun ucundaki üç komşulu bir köşe, $v$'de iki ayrıt daha verir, çünkü yol, köşenin üç ayrıtından birini kullanır. Yolun yalnızca bir köşesi varsa bu köşe iki çift katlı ayrıtın üzerindedir ya da iki başka komşusuyla birlikte bir çift katlı ayrıtın üzerindedir. Bütün durumlarda aynı köşede en az dört ayrıt buluşur ve bu, 4. kuralla çelişir. Demek ki en çok bir özel yer vardır.

Özel yer yoksa her köşenin en çok iki komşusu vardır ve bütün ayrıtlar teklidir. $\Gamma$ bağlantılı ve döngüsüz olduğundan bir zincirdir, yani $A_n$'nin çizgesidir.

*3. adım: tek bir çift katlı ayrıt.* Hiçbir köşenin üç komşusu yoktur, dolayısıyla $\Gamma$, tek bir çift katlı ayrıtı olan bir zincirdir. $p, q \geq 1$ olmak üzere köşelerini $u_1, \dots, u_p, v_q, \dots, v_1$ olarak yazarız; çift katlı ayrıt $u_p$ ile $v_q$ arasındadır. Şunları koyalım:
$$ u = \sum_{i=1}^{p} iu_i, \qquad v = \sum_{i=1}^{q} iv_i . $$
$2(u_i, u_{i+1}) = -1$ olduğundan
$$ (u, u) = \sum_{i=1}^{p} i^2 - \sum_{i=1}^{p-1} i(i + 1) = p^2 - \sum_{i=1}^{p-1} i = \frac{p(p + 1)}{2} . $$ {#eq:dynk-arm-length}
Aynı biçimde $(v, v) = q(q + 1)/2$'dir. Yalnızca $u_p$ ile $v_q$ birleştirilmiştir ve $(u_p, v_q)^2 = \tfrac12$'dir. Demek ki $(u, v)^2 = p^2q^2/2$'dir. $u$ ve $v$ vektörleri doğrusal bağımsızdır, dolayısıyla Cauchy ve Schwarz eşitsizliği (@thm:orth-cauchy-schwarz) kesin eşitsizlik olarak geçerlidir:
$$ \frac{p^2q^2}{2} < \frac{p(p + 1)}{2} \cdot \frac{q(q + 1)}{2} . $$
$pq/4$'e böler ve $2pq < (p + 1)(q + 1)$ elde ederiz. Bu, $(p - 1)(q - 1) < 2$ ile aynıdır. Demek ki $p = 1$ ya da $q = 1$ ya da $p = q = 2$'dir. İlk iki durumda çift katlı ayrıt, $B_n$ ve $C_n$'deki gibi zincirin bir ucundadır. Son durumda çizge $F_4$'ün çizgesidir.

*4. adım: üç komşusu olan tek bir köşe.* Bütün ayrıtlar teklidir, dolayısıyla $\Gamma$, $p \geq q \geq r \geq 2$ olan bir $T_{p,q,r}$ ağacıdır. $z$ ortak köşe olsun. $u_1, \dots, u_{p-1}$ birinci kolun öteki köşeleri olsun; burada $u_1$ uçtur ve $u_{p-1}$, $z$ ile birleştirilmiştir. $u = \sum_{i=1}^{p-1} iu_i$ koyalım. $p$ yerine $p - 1$ ile @eq:dynk-arm-length gereğince $(u, u) = (p - 1)p/2$'dir. Ayrıca $(u, z) = -(p - 1)/2$'dir. Demek ki $u$ ile $z$ arasındaki $\theta_p$ açısı için
$$ \cos^2\theta_p = \frac{(u, z)^2}{(u, u)(z, z)} = \frac{(p - 1)^2}{4} \cdot \frac{2}{(p - 1)p} = \frac{p - 1}{2p} = \frac12\left(1 - \frac1p\right) . $$ {#eq:dynk-arm-angle}
Öteki kollar, $p$ yerine $q$ ve $r$ ile $v$ ve $w$ vektörlerini verir. Farklı kollar arasında ayrıt olmadığından $u$, $v$, $w$ vektörleri birbirine ortogonaldir. $z$ bunların gerdiği uzayda olmadığından, bu uzaya izdüşümü $z$'den kısadır. İzdüşümün uzunluğunun karesi üç $\cos^2$ sayısının toplamıdır. Demek ki
$$ \frac12\left(1 - \frac1p\right) + \frac12\left(1 - \frac1q\right) + \frac12\left(1 - \frac1r\right) < 1, \qquad \text{yani} \qquad \frac1p + \frac1q + \frac1r > 1 . $$ {#eq:dynk-pqr}
$p \geq q \geq r$'den $3/r > 1$ elde ederiz, dolayısıyla $r = 2$'dir. O zaman $1/p + 1/q > \tfrac12$'dir. Demek ki $2/q > \tfrac12$ ve $q \in \{2, 3\}$'tür. $q = 2$ için her $p \geq 2$ olabilir. $T_{p,2,2}$ ağacının $n = p + 2$ köşesi vardır ve bu ağaç, $n \geq 4$ olan $D_n$'nin çizgesidir. $q = 3$ için $1/p > \tfrac16$ gerekir, dolayısıyla $p \in \{3, 4, 5\}$'tir. $T_{3,3,2}$, $T_{4,3,2}$ ve $T_{5,3,2}$ ağaçlarının $6$, $7$ ve $8$ köşesi vardır. Bunlar $E_6$, $E_7$ ve $E_8$'in çizgeleridir.

*5. adım: oklar.* Yalnızca tekli ayrıtları olan bir çizge zaten bir Dynkin diyagramıdır. Öteki çizgelerin yalnızca bir çok katlı ayrıtı vardır ve oku için iki seçim vardır.

- $G_2$ ve $n = 2$ olan çift katlı ayrıt: iki köşenin yerlerini değiştirirsek bir seçim öteki olur. Demek ki her biri için yalnızca bir diyagram vardır: $G_2$ ve $B_2$.
- $n \geq 3$ olan ve çift katlı ayrıtı bir uçta bulunan zincir: ok son köşeye doğru ya da ondan uzağa doğru gösterir. Bu, $B_n$ ve $C_n$'yi verir. Bunlar farklıdır, çünkü bu çizgelerin her izomorfizması son köşeyi sabit bırakır.
- $p = q = 2$ olan zincir: zincirin sırasını tersine çevirirsek bir seçim öteki olur. Demek ki yalnızca bir diyagram, $F_4$ vardır.

*Tekrar yoktur.* Çizgesi aynı olan diyagramları 5. adımda karşılaştırdık. Öteki bütün çiftlerin çizgeleri farklıdır. Köşe sayısında, çok katlı ayrıtlarda, çift katlı ayrıtın yerinde ya da kolların uzunluklarında ayrılırlar.
:::

@eq:dynk-pqr eşitsizliği yalnızca gerekli değildir. $T_{p,q,r}$'ye, köşegeninde $2$ ve her ayrıt için $-1$ olan matrisi verin ve $q$ ile $r$ sabit tutulurken bu matrisin determinantı $x_p$ olsun. $p = 1$ için $q + r - 1$ köşeli bir zincir vardır, dolayısıyla $x_1 = q + r$'dir. Şimdi birinci kolun ucunu kaldırın. @eq:dynk-leaf açılımı gereğince $p \geq 3$ için $x_p = 2x_{p-1} - x_{p-2}$'dir. $p = 2$ için ucun komşusu ortak köşedir. İkisi de kaldırılınca $q - 1$ ve $r - 1$ köşeli iki zincir kalır, dolayısıyla $x_2 = 2(q + r) - qr$'dir. Demek ki her adım aynı $q + r - qr$ sayısını ekler ve $x_p = qr + p(q + r - qr)$'dir. Bu şudur:
$$ \det T_{p,q,r} = pqr\left(\frac1p + \frac1q + \frac1r - 1\right) . $$ {#eq:dynk-tpqr-det}
Eşitsizliğin geçerli olduğunu varsayalım. Ağacı, ikinci ve üçüncü kolun zincirinden başlayarak kurun ve sonra birinci kolun köşelerini birer birer ekleyin. Her adım bir zincir ya da $k \leq p$ olan bir $T_{k,q,r}$ ağacı verir. $1/k \geq 1/p$ olduğundan bunların bütün determinantları pozitiftir. Demek ki matris, öncü minörler testi (@thm:positive-definite-tests) gereğince pozitif tanımlıdır ve yarısı, kabul edilebilir bir kümenin iç çarpımlarını içerir.

$(5, 3, 2)$ için bu $6 + 10 + 15 - 30 = 1$'dir, yani $E_8$'in determinantıdır. Toplamı $1$'e eşit olan üç üçlü $(3, 3, 3)$, $(4, 4, 2)$ ve $(6, 3, 2)$'dir ve bunların ağaçlarının determinantı $0$'dır. Aynı üçlüler, düzlemin açıları $\pi/p$, $\pi/q$, $\pi/r$ olan eş üçgenlerle döşemelerini betimler. Toplamı $1$'den büyük olan üçlüler, aynı biçimde küreye ve düzgün çokyüzlülere aittir.

## Bilgisayarla bir arama

Teoremi küçük rankta geometri olmadan test edebiliriz. Bir tam sayı kare matrisi üç koşulu sağlıyorsa sonlu tipte olduğunu söyleriz. Köşegen elemanlar $2$'dir. Öteki elemanlar $\leq 0$'dır ve ancak ve ancak $c_{ji} = 0$ ise $c_{ij} = 0$'dır. Bütün esas minörler pozitiftir. @prop:dynk-det önermesinin 1. maddesi gereğince her Cartan matrisi sonlu tiptedir.

::: algorithm alg:dynk-posdef (Sonlu tipte matrisler)
Girdi: bir $n$ rankı. Çıktı: rankı $n$ olan, sonlu tipte bütün matrisler.

1. Yalnızca $(2)$ matrisini içeren listeyle başlayın.
2. $n - 1$ kez tekrarlayın: listedeki her matris için, mümkün olan bütün yollarla bir satır ve bir sütun daha ekleyin. Yeni eleman ikilileri $(0, 0)$ ya da $a, b \in \{1, 2, 3\}$ olmak üzere $(-a, -b)$'dir. Yeni bir matrisi, son satırı içeren esas minörleri pozitifse tutun.
3. Listeyi döndürün.
:::

İki satırlı bir minör $4 - c_{ij}c_{ji}$'dir, dolayısıyla $0, -1, -2, -3$ elemanları yeter. Son satırı içermeyen minörler daha önceki bir turda test edilmiştir.

```go file=examples/A9/dynkin/dynkin.go region=posdef
found := []Matrix{{{2}}}
for range n - 1 {
    var next []Matrix
    for _, c := range found {
        for _, d := range border(c) { // one more row and column
            if positive(d) { // the new principal minors
                next = append(next, d)
            }
        }
    }
    found = next
}
return found
```

Program, çizgesi bağlantılı olan matrisleri tutar ve onları yeniden sıralanış farkıyla sayar.

| Rank | $1$ | $2$ | $3$ | $4$ |
| --- | --- | --- | --- | --- |
| Sonlu tipte bağlantılı matrisler | $1$ | $5$ | $15$ | $88$ |
| Yeniden sıralanış farkıyla | $1$ | $3$ | $3$ | $5$ |
| Tipler | $A_1$ | $A_2, B_2, G_2$ | $A_3, B_3, C_3$ | $A_4, B_4, C_4, D_4, F_4$ |

Arama, teoremin tiplerini bulur ve başka hiçbir şey bulmaz. Sonraki örneğin gösterdiği gibi bu her rankta doğrudur.

::: example ex:dynk-finite-type (Sonlu tipteki her matris bir Cartan matrisidir)
$C$ sonlu tipte olsun. $S$, köşegeninde $2$ ve öteki yerlerinde $-\sqrt{c_{ij}c_{ji}}$ olan simetrik matris olsun. Önce $C$'nin çizgesinde döngü olmadığını varsayalım. Bir esas minörün açılımında yalnızca $c_{ij}c_{ji}$ çiftleri üzerindeki çarpımlar kalır, dolayısıyla $S$ ile $C$'nin esas minörleri aynıdır. Demek ki $S$ pozitif tanımlıdır ve $\tfrac12S$, kabul edilebilir bir kümenin iç çarpımlarını içerir.

Şimdi bir döngü olduğunu varsayalım ve en kısa bir döngü alalım. $C$'nin bu döngüye ait parçasının determinantında iki terim daha vardır: $-P_1$ ve $-P_2$; burada $P_1$ ve $P_2$, $|c_{ij}|$'lerin döngü çevresindeki iki yönde çarpımlarıdır. $S$ için ikisinin de yerini $-\sqrt{P_1P_2}$ alır. $P_1 + P_2 \geq 2\sqrt{P_1P_2}$ olduğundan $S$'nin determinantı en az $C$'ninki kadardır, dolayısıyla pozitiftir. Daha küçük minörler önceki gibi uyuşur. Demek ki $S$'nin bu parçası pozitif tanımlıdır ve döngüsü olan kabul edilebilir bir küme verir; bu, 3. kuralla çelişir.

Demek ki @thm:dynk-diagrams teoreminin ispatı $C$'ye uygulanır. Çizge bağlantılıysa $C$, dokuz tipten birinin matrisinin bir yeniden sıralanışıdır. Kısım 9.6 gereğince bunların her biri bir Cartan matrisidir ve birkaç bileşeni olan bir matris böyle bloklardan kurulur.
:::

::: check chk:dynk-classification-diagrams
1. $p \geq q \geq r \geq 2$ ve $1/p + 1/q + 1/r > 1$ olan $(p, q, r)$ üçlülerinden, $T_{p,q,r}$'nin tam olarak $7$ köşesi olanları bulun.
2. Beş köşeli ve çift katlı ayrıtı ikinci ile üçüncü köşe arasında olan zincir neden bir tabanın Coxeter çizgesi değildir?
3. Kaç matris $D_4$'ün Cartan matrisinin bir yeniden sıralanışıdır?
:::
