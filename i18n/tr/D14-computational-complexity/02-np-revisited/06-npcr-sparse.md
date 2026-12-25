---
title: Seyrek kümeler
source: content/D14-computational-complexity/02-np-revisited/06-npcr-sparse.md
source_hash: "8396f3e3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Seyrek bir $S$ kümesi için $\mathrm{SAT} \le_p S$ olduğunu varsayalım (@def:npcr-tally). O zaman indirgeme, $n$ uzunluğundaki üstel sayıda sağlanabilir formülü polinom sayıda kelimeye gönderir. Bu yüzden farklı formüller için sık sık aynı kelimeyi vermek zorundadır ve aynı değere sahip iki formülün ya her ikisi de sağlanabilirdir ya da her ikisi de sağlanabilir değildir.

::: theorem thm:npcr-mahaney (Mahaney) {lean="none: not in Mathlib"}
$\mathrm{P} \neq \mathrm{NP}$ ise hiçbir seyrek küme NP-zor değildir. Yani seyrek bir $S$ kümesi için $\mathrm{SAT} \le_p S$ ise $\mathrm{P} = \mathrm{NP}$ olur.
:::

Bu teoreme [[mahaney-theorem|**Mahaney teoremi**]] (Mahaney's theorem) denir [@mahaney1982]. M. Ogiwara ile O. Watanabe'nin daha kısa ispatını izliyoruz [@ogiwarawatanabe1991]. $S$ kümesinin $\mathrm{NP}$ içinde olması gerekmez. Polinomunun var olması yeterlidir.

## Sol taraf hakkında sorular

$m$ değişkenli bir $\varphi$ formülü için atamalar $\{0, 1\}^m$ içindeki kelimelerdir ve onları sayılar olarak soldan sağa sıralarız. $\varphi$ için bir soru, $S$ içinde ya da $S$ dışında yalnızca bir kelime verir ve karşılaştıracak bir şeyimiz olmaz. Bu yüzden her atama için bir soru sorarız.

::: definition def:npcr-left-set (Sol küme) {lean="none: not in Mathlib"}
$\mathrm{SAT}$ kümesinin $\mathrm{Left}$ ile gösterilen [[left-set|**sol küme**]]si (left set), $\varphi$'nin $b \leq a$ olan bir sağlayan ataması bulunan $\langle \varphi, a \rangle$ ikililerinden oluşur. Burada $\varphi$, $m$ değişkenli bir formüldür ve $a, b \in \{0, 1\}^m$ ikili sayı yazımları olarak karşılaştırılır.
:::

$\mathrm{Left}$ kümesi $\mathrm{NP}$ içindedir, çünkü $b$ bir sertifikadır. $\varphi$ sağlanabilir olsun ve $a^*$ onun en soldaki sağlayan ataması olsun. O zaman $\langle \varphi, a \rangle \in \mathrm{Left}$ ancak ve ancak $a \geq a^*$ ise doğrudur. Böylece @fig:npcr-left-set içindeki gibi, $a^*$'ın solunda bütün cevaplar hayır, $a^*$'dan itibaren bütün cevaplar evettir. Bu sınırı bulmak istiyoruz.

::: figure fig:npcr-left-set {fig=d14-npcr-left-set width=0.95}
@ex:npcr-pruning içindeki formülün $32$ ataması. Sağlayan atamaların çevresinde bir halka vardır. Sol küme, cevabı evet olan dolu noktaları içerir: en soldaki sağlayan atama $a^* = 01101$'den itibaren bütün atamalar.
:::

Şimdi $S$, $p$ polinomuyla seyrek olsun ve $\mathrm{SAT} \le_p S$ olsun. O zaman $|f(w)| \leq q(|w|)$ olan bir $f$ fonksiyonuyla $\mathrm{Left} \le_p S$ olur; burada $q$, azalmayan aldığımız bir polinomdur. $\varphi$'yi sabit tutalım ve $f(\langle \varphi, a \rangle)$ kelimesine $a$'nın *etiketi* diyelim. $\varphi$ için bütün etiketlerin uzunluğu en çok $q(N)$'dir; burada $N$, $\langle \varphi, a \rangle$ ikilisinin uzunluğudur. Bu yüzden $a \geq a^*$ olanların etiketleri en çok $B = p(q(N))$ farklı kelimedir ve hepsi $S$ içindedir. $a < a^*$ olanların etiketleri $S$ içinde değildir. Bir etiketin $S$ içinde olup olmadığını test edemeyiz ama etiketleri karşılaştırabiliriz.

## Budamalı arama

$l = 0, 1, \dots, m$ için, $a^*$'ın ilk $l$ harfine aday olanların bir listesini kurarız. $l$ harfli bir $u$ kelimesine, $u$ ile başlayan bütün atamaların aralığı karşılık gelir. Bu aralığın sağ ucu $u1^{m-l}$'dir ve $u$'ya sağ ucunun etiketini veririz.

::: algorithm alg:npcr-pruning (En soldaki sağlayan atamayı arama)
Yalnızca boş kelimeyi içeren listeyle başlayın. $l = 1, \dots, m$ için şunları yapın.

1. *Bölme.* Listedeki her $u$'nun yerine $u0$ ve $u1$ koyun.
2. *Eşit etiketler.* Listedeki birkaç kelimenin etiketi aynıysa bunlardan yalnızca en soldakini tutun.
3. *Fazlalık.* $B$'den fazla kelime kaldıysa yalnızca en sağdaki $B$ kelimeyi tutun.

Sonda listedeki her atamayı test edin. Biri $\varphi$'yi sağlıyorsa evet cevabını verin. Aksi hâlde hayır cevabını verin.
:::

::: lemma lem:npcr-pruning (Budama en soldaki atamayı hiçbir zaman kaybetmez) {lean="none: tested in the program"}
$\varphi$ sağlanabilir olsun. Her $l$ turundan sonra liste, $a^*$'ın ilk $l$ harfinden oluşan $u^*$ kelimesini içerir.
:::

::: proof
$l$ üzerinde tümevarım kullanırız. Bölmeden sonra $u^*$ listededir. $u^*$'ın sağ ucu en az $a^*$'dır, bu yüzden etiketi $S$ içindedir.

*Eşit etiketler.* Adım 2'nin $u^*$'ı sildiğini varsayalım. O zaman listedeki bir $u' < u^*$ kelimesinin etiketi aynıdır, bu yüzden $u'$'nün etiketi $S$ içindedir. İndirgeme gereğince $u'$'nün sağ ucu en az $a^*$'dır. Ama $u'$'nün aralığı, $a^*$'ı içeren $u^*$ aralığının solundadır. Bu yüzden $u'$'nün sağ ucu $a^*$'dan küçüktür, bu bir çelişkidir.

*Fazlalık.* Adım 2'den sonra listedeki bütün etiketler farklıdır. Listedeki $u \geq u^*$ kelimelerinin sağ uçları en az $a^*$'dır, bu yüzden etiketleri $S$ içindedir. Böyle en çok $B$ etiket vardır, bu yüzden böyle en çok $B$ kelime vardır. Bunlar listenin en sağındakilerdir ve $u^*$ onlardan biridir. Bu yüzden Adım 3 onu tutar.
:::

::: proof (@thm:npcr-mahaney için ispat)
@alg:npcr-pruning ile verilen algoritmayı çalıştırın. Algoritma her turda en çok $2B$ etiket hesaplar ve sonda en çok $B$ atamayı test eder. $B$ sayısı $\varphi$'nin uzunluğuna göre polinomdur, bir etiket için gereken zaman da öyledir. $\varphi$ sağlanabilir ise lemma gereğince son liste $a^*$'ı içerir ve cevap evettir. $\varphi$ sağlanabilir değilse hiçbir test başarılı olmaz ve cevap hayırdır. ($\varphi$'nin hiç değişkeni yoksa onu doğrudan test edin.) Böylece $\mathrm{SAT} \in \mathrm{P}$ ve $\mathrm{P} = \mathrm{NP}$ olur.
:::

::: example ex:npcr-pruning (Beş değişken ve üç etiket)
$\varphi = (x_1 \vee x_2) \wedge (x_1 \vee x_3) \wedge (x_1 \vee x_4 \vee x_5) \wedge (\neg x_1 \vee \neg x_3) \wedge (\neg x_4 \vee \neg x_5)$ olsun. Sekiz sağlayan ataması vardır ve en soldaki $a^* = 01101$'dir. Etiketleri kendimiz uydururuz ve $a$'yı bir sayı olarak okuruz. $a \geq a^*$ ise etiketi $j = a \bmod 3$ olmak üzere $s_j$'dir ve bu üç kelime $S$ içindedir. $a < a^*$ ise etiketi $j = a \bmod 5$ olmak üzere $t_j$'dir ve bu kelimeler $S$ içinde değildir. Böylece $B = 3$ olur.

| Tur | Bölmeden sonraki liste, etiketlerle | Eşit olduğu için silinen | Fazla olduğu için silinen |
| --- | --- | --- | --- |
| $1$ | $0 : s_0$, $1 : s_1$ | | |
| $2$ | $00 : t_2$, $01 : s_0$, $10 : s_2$, $11 : s_1$ | | $00$ |
| $3$ | $010 : t_1$, $011 : s_0$, $100 : s_1$, $101 : s_2$, $110 : s_0$, $111 : s_1$ | $110$, $111$ | $010$ |
| $4$ | $0110 : s_1$, $0111 : s_0$, $1000 : s_2$, $1001 : s_1$, $1010 : s_0$, $1011 : s_2$ | $1001$, $1010$, $1011$ | |
| $5$ | $01100 : t_2$, $01101 : s_1$, $01110 : s_2$, $01111 : s_0$, $10000 : s_1$, $10001 : s_2$ | $10000$, $10001$ | $01100$ |

Son listenin ilk kelimesi $\varphi$'yi sağlar. Arama $24$ etiket hesaplamıştır, ağacın ise kökün altında $62$ düğümü vardır. @fig:npcr-pruning listeleri gösterir.
:::

::: figure fig:npcr-pruning {fig=d14-npcr-pruning width=1.0}
@ex:npcr-pruning içindeki arama. Her satır bir turdur ve her kutu, bölmeden sonra listede bulunan bir kelimenin aralığıdır. Dolu kutular tutulur. Çizgili bir kutunun etiketi, solundaki bir kutunun etiketiyle aynıdır; boş bir kutu ise fazla gelmiştir. Kesikli çizgi en soldaki sağlayan atamadadır.
:::

Programda kelimeler $m$ ikili basamaklı sayılardır ve `label`, $f$ fonksiyonudur.

```go file=examples/D14/npsets/prune.go region=prune
// Pruned looks for the least word a of m letters with ok(a). The words are numbers with m binary
// digits. The label of a word is label(a), and the search knows only this: if a0 is the least word
// with ok(a0), then the words from a0 on have at most bound different labels, and no word below a0
// has one of these.
func Pruned(m, bound int, label func(uint) string, ok func(uint) bool) (a uint, found bool, levels []Level) {
    list := []uint{0} // the prefixes of the present level, in increasing order
    for l := 1; l <= m; l++ {
        var next, kept []uint
        for _, u := range list {
            next = append(next, 2*u, 2*u+1)
        }
        seen := map[string]bool{}
        for _, u := range next {
            end := (u+1)<<(m-l) - 1 // the last word with the prefix u
            if s := label(end); !seen[s] {
                seen[s] = true
                kept = append(kept, u)
            }
        }
        list = kept[max(0, len(kept)-bound):]
        levels = append(levels, Level{next, list})
    }
    for _, a := range list {
        if ok(a) {
            return a, true, levels
        }
    }
    return 0, false, levels
}
```

@exr:npcr-compute-pruning onu rastgele formüller üzerinde çalıştırır. $\mathrm{SAT}$ yerine kâhinli makineler için NP-tam bir küme koyarsak teoremin ispatı görelileşir.

::: check chk:npcr-sparse
1. @ex:npcr-pruning içinde $a^*$ aynı ve $B = 3$ olsun, ama bütün $a < a^*$ atamalarının etiketi aynı $t_0$ olsun. Algoritma yine de $a^*$'ı bulur mu?
2. $u$'ya, aralığının *sol* ucu olan $u0^{m-l}$'nin etiketini verirsek ispatta ne yanlış gider?
3. $S$ kümesinin, uzunluğu en çok $n$ olan en çok $2^{\sqrt n}$ kelimesi vardır ve $\mathrm{SAT} \le_p S$ olur. İspat ne verir?
:::
