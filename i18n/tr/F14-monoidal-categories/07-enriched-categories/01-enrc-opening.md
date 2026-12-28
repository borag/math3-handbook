---
title: Bir uzaklık, bir morfizmalar kümesidir
source: content/F14-monoidal-categories/07-enriched-categories/01-enrc-opening.md
source_hash: "4efc824e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir kasabada dört meydan $a$, $b$, $c$, $d$ ve altı tek yönlü sokak vardır. $a$'dan $b$'ye $2$, $b$'den $c$'ye $3$, $c$'den $d$'ye $1$ ve $d$'den $a$'ya $5$ dakika gerekir. İki sokak daha vardır: biri $a$'dan $c$'ye $7$ dakikada, öbürü $c$'den $a$'ya $9$ dakikada gider. İki meydan arasındaki en iyi yolculuk ne kadar sürer ve bu süreler hangi kurallara uyar?

## İki kural

Kimse $a$'dan $c$'ye giden sokağı kullanmaz: $b$ üzerinden giden yol $2 + 3 = 5$ dakika ister. $t(x, y)$, $x$'ten $y$'ye en iyi yolculuğun süresi olsun. O zaman $t(a, c) = 5$ ve $d$ üzerinden giden yolla $t(c, a) = 1 + 5 = 6$ olur. Dönüş yolu gidiş yolundan uzun sürer, dolayısıyla $t$ bir metrik değildir. Yine de iki kural bütün meydanlar için geçerlidir:
$$ 0 \ge t(x, x) , \qquad t(y, z) + t(x, y) \ge t(x, z) . $$ {#eq:enrc-two-rules}
Birincisi, olduğunuz yerde bedelsiz kalabileceğinizi söyler. İkincisi, $x$'ten $y$'ye bir yolculuk ile $y$'den $z$'ye bir yolculuğun, $x$'ten $z$'ye bir yolculuk verdiğini söyler.

Şimdi bir $\mathcal{C}$ kategorisine bakın. Bütün nesneler için kümeler arasında iki dönüşüm vardır:
$$ 1 \to \operatorname{Hom}(x, x) , \qquad \operatorname{Hom}(y, z) \times \operatorname{Hom}(x, y) \to \operatorname{Hom}(x, z) . $$ {#eq:enrc-two-maps}
Birincisi birim morfizmayı seçer, ikincisi bileşkedir. İki gösterimin biçimi aynıdır. $t(x, y)$ sayısı $\operatorname{Hom}(x, y)$ kümesinin, toplam çarpımın, $0$ tek noktalı kümenin, $\ge$ işareti de bir okun yerini tutar. Bu, @fig:enrc-two-readings içindeki eşleşmedir.

## İki değerli tek bir tanım

Sayıları bir kategori olarak görürsek eşleşme tam olur. Bu kategorinin nesneleri $[0, \infty]$'un elemanlarıdır; $u \ge v$ ise bir tek $u \to v$ morfizması vardır, değilse hiç yoktur. Toplam, onu birimi $0$ olan bir monoidal kategori yapar. O zaman @eq:enrc-two-rules kurallarını sağlayan bir süre tablosu, $t(x, y)$ “hom nesneleri”, bir $0 \to t(x, x)$ birim morfizması ve bir $t(y, z) + t(x, y) \to t(x, z)$ bileşkesi olan bir nesneler kümesidir.

Demek ki bileşke için morfizma kümeleri gerekmez. Gereken, hom nesnelerinin içinde yaşadığı bir $\mathcal{V}$ monoidal kategorisidir. Bu, $\mathcal{V}$ üzerinde bir *zenginleştirilmiş kategori* verir. Lawvere, metrik uzayların bu okunuşunu 1973'te yayımladı [@lawvere1973].

Bütün zenginleştirilmiş kategoriler hakkındaki bir teorem, hem kategoriler hakkında hem uzaklıklar hakkında bir teoremdir. Yoneda lemması, bir metrik uzayın bir noktasının bütün noktalara olan uzaklıklarıyla bilindiğini söyleyecek.

Bir uyarı: oklar büyükten küçüğe gider. Bu yüzden bu kategoride sayıların bir çarpımı bir supremumdur.

::: check chk:enrc-opening
1. Kasabada $t(b, a)$ ve $t(d, c)$ değerlerini bulun.
2. $u \ge v$ için $u \to v$ okları olan $[0, \infty]$ kategorisinde, hangi nesneye her nesneden tam olarak bir ok gider?
:::
