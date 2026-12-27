---
title: Henüz var olmayan bir küme
source: content/F9-forcing/05-forcing-theorem/01-fnam-opening.md
source_hash: "9e2e3d6d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir seçime bağlı olan bir kümeden söz etmek istiyorsunuz ve seçim henüz yapılmadı. Bugün ne yazabilirsiniz?

## Bir eleman ile bir koşuldan oluşan ikililer

Üç koşulu $\mathbb{1}$, $a$ ve $b$ olan zorlama kısmi sıralı kümesini alın; burada $a$ ile $b$ bağdaşmaz (@ex:fpos-three-conditions). Her zamanki gibi $p \le q$, $p$'nin daha güçlü koşul olduğu anlamına gelir: $p$ daha çok şey söyler. İki jenerik filtre vardır:
$$ G_a = \{\mathbb{1}, a\} \qquad \text{ve} \qquad G_b = \{\mathbb{1}, b\} . $$
İstediğimiz küme, filtre $G_a$ ise $\emptyset$'yi içerir, filtre $G_b$ ise boştur.

Bir liste yazarız. Her kayıt bir ikilidir: bir eleman ve bir koşul. $(x, p)$ ikilisi “$p$ filtredeyse $x$ bir elemandır” der. Kümemizin listesi $\tau = \{(\emptyset, a)\}$ olur. $G_a$ filtresi için kayıt sayılır ve sonuç $\{\emptyset\}$ olur. $G_b$ için kayıt sayılmaz ve sonuç $\emptyset$ olur.

Yeni kümenin elemanları da seçime bağlı olabilir. Bu yüzden bir kaydın ilk parçası yine böyle bir liste olmalıdır. Bu listelere *ad* deriz: bir ad, bir ad ile bir koşuldan oluşan ikililerin bir kümesidir. Bu bir kısır döngü gibi görünür ama bir özyinelemedir. Boş küme bir addır, çünkü hiç kaydı yoktur. Onunla $(\emptyset, a)$ kaydını, sonra bu kaydı içeren adları, sonra adların adlarını kurarız.

@fig:fnam-opening, $\sigma = \{(\emptyset, a), (\{(\emptyset, \mathbb{1})\}, b)\}$ adını gösterir. Bu adın iki kaydının ilk parçaları $\emptyset$ ve $\{(\emptyset, \mathbb{1})\}$ olur. Resmin ikinci kısmı için bir sözcüğe daha ihtiyaç vardır. Bir adın bir filtre için *değeri*, adın her düzeyinde yalnızca koşulu filtrede olan kayıtlar sayıldığında elde ettiğimiz kümedir.

## Boş ad üzerindeki bütün adlar

Kaç adın kayıtlarında yalnızca boş ad bulunur? Olası kayıtlar $(\emptyset, \mathbb{1})$, $(\emptyset, a)$ ve $(\emptyset, b)$ kayıtlarıdır. Demek ki $2^3 = 8$ ad vardır. Her birinin değeri $\emptyset$ ya da $\{\emptyset\}$ olur. En az bir kayıt sayılıyorsa değer $\{\emptyset\}$ olur. $0 = \emptyset$ ve $1 = \{\emptyset\}$ yazın.

| ad | $G_a$ için değer | $G_b$ için değer |
|---|---|---|
| $\emptyset$ | 0 | 0 |
| $\{(\emptyset, a)\}$ | 1 | 0 |
| $\{(\emptyset, b)\}$ | 0 | 1 |
| $\{(\emptyset, a), (\emptyset, b)\}$ | 1 | 1 |
| $\{(\emptyset, \mathbb{1})\}$ | 1 | 1 |
| $\{(\emptyset, \mathbb{1}), (\emptyset, a)\}$ | 1 | 1 |
| $\{(\emptyset, \mathbb{1}), (\emptyset, b)\}$ | 1 | 1 |
| $\{(\emptyset, \mathbb{1}), (\emptyset, a), (\emptyset, b)\}$ | 1 | 1 |

Bir adın değeri her iki filtre için $0$, bir adınki yalnızca $G_a$ için $1$, bir adınki yalnızca $G_b$ için $1$, beş adınki ise her iki filtre için $1$ olur. Demek ki farklı adlar her filtre için aynı değeri alabilir. Burada 8 ad vardır ama yalnızca 4 farklı davranış vardır.

## Model ne söyleyebilir

Şimdi $M$, bu koşulları içeren, ZFC'nin sayılabilir geçişken bir modeli olsun. $M$'de yaşayan bir kişi 8 adın hepsine erişebilir ve bütün tabloyu hesaplayabilir. Bu kişi hangi filtreyi aldığımızı bilmez ve bilmesi de gerekmez.

Üç koşul için bu bir oyundur, çünkü her iki filtre de $M$'dedir. Şimdi $\omega$'dan $2$'ye sonlu kısmi fonksiyonların kısmi sıralı kümesi $\operatorname{Fn}(\omega, 2)$'yi alın. Bunun jenerik filtreleri $M$'de *değildir* (@prop:fpos-generic-function). $M$'nin dışında bunlardan birini, $G$'yi alırız. $G$, $M$'deki hiç kimsenin görmediği yeni bir gerçek sayı verir. Ama adlar ikililerden oluşan listelerdir ve $M$'dedirler. Bu yüzden $M$'deki kişinin elinde yeni gerçek sayı için bir ad olabilir ama kişi bu adın değerini hesaplayamaz.

Kişi, yalnızca adı ortada olan bir küme hakkında ne bilir? Kişi koşullarla akıl yürütebilir. “$\{(0, 1)\}$ koşulu filtredeyse $0$ yeni kümenin bir elemanıdır.” Bu bölümün amacı, böyle cümlelerin yeterli olduğunu göstermektir. Üç soru vardır.

1. Adların bütün değerleri birlikte bir $M[G]$ kümesi oluşturur. Bu kümenin içinde ne vardır?
2. $M$'deki kişi $M[G]$ hakkındaki hangi önermeleri, hangi koşullardan öngörebilir?
3. $M[G]$, ZFC'nin bir modeli midir?

İkinci sorunun cevabı zorlama teoremidir. $M$'deki kişi, $M[G]$'de doğru olan *her* önermeyi $G$'de olan bir koşuldan öngörebilir. O zaman üçüncü sorunun cevabı evet olur.

::: check chk:fnam-opening
1. $\{(\{(\emptyset, a)\}, \mathbb{1})\}$ adının $G_a$ için ve $G_b$ için değerini bulun.
2. $\{\mathbb{1}, a, b\}$ üzerinde, değeri $G_a$ için $\{1\}$ ve $G_b$ için $\emptyset$ olan bir ad yazın.
3. Yalnızca bir $\mathbb{1}$ koşulu olan kısmi sıralı küme için boş ad üzerinde kaç ad vardır? $n$ koşullu bir kısmi sıralı küme için kaç ad vardır?
:::
