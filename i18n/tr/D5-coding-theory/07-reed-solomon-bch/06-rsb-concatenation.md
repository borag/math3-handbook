---
title: "Zincirleme kodlar"
source: content/D5-coding-theory/07-reed-solomon-bch/06-rsb-concatenation.md
source_hash: "0ea63ab4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Büyük bir alfabeden küçük bir alfabeye giden başka bir yol vardır. Her büyük harfi küçük harflerle yazar ve bunları ikinci bir kodla koruruz.

## Art arda iki kod

::: definition def:rsb-concatenated (Zincirleme kod)
$C_{\mathrm{out}}$, $\mathbb{F}_{q^m}$ üzerinde bir $[N, K, D]$ kodu olsun; buna **dış kod** (outer code) denir. $C_{\mathrm{in}}$, $\mathbb{F}_q$ üzerinde bir $[n, m, d]$ kodu olsun; buna **iç kod** (inner code) denir. $\varphi \colon \mathbb{F}_{q^m} \to C_{\mathrm{in}}$ de $\mathbb{F}_q$-doğrusal, birebir örten bir dönüşüm olsun. **Zincirleme kod** (concatenated code) şudur:
$$ \{ (\varphi(c_1), \varphi(c_2), \dots, \varphi(c_N)) : c \in C_{\mathrm{out}} \} \subseteq \mathbb{F}_q^{Nn} . $$
:::

::: lean def:rsb-concatenated
:::

İç kodun boyutu tam olarak $m$'dir, dolayısıyla dış kodun her harfi iç kod için bir iletidir (@fig:rsb-concat). $\mathbb{F}_{q^m}$'nin bir tabanı ve $C_{\mathrm{in}}$'in bir üreteç matrisi böyle bir $\varphi$ dönüşümü verir.

::: figure fig:rsb-concat {fig=d5-rsb-concat width=1}
Noktaları $\alpha^0, \dots, \alpha^6$ olan $\operatorname{RS}_8[7, 3]$'ün bir kod kelimesi ve her harfin altında onun $[7, 3, 4]$ simpleks kodundaki kod kelimesi. Sıfırdan farklı sütunların her birinin ağırlığı 4'tür. Dış kelimenin sıfırdan farklı beş harfi vardır, dolayısıyla bütün kelimenin ağırlığı 20'dir.
:::

::: theorem thm:rsb-concatenated (Bir zincirleme kodun parametreleri)
$\mathbb{F}_{q^m}$ üzerindeki bir $[N, K, D]$ kodu ile $\mathbb{F}_q$ üzerindeki bir $[n, m, d]$ kodunun zincirleme kodu, $\mathbb{F}_q$ üzerinde bir $[Nn, Km]$ kodudur. En küçük uzaklığı en az $dD$'dir.
:::

::: proof
$c \mapsto (\varphi(c_1), \dots, \varphi(c_N))$ dönüşümü $\mathbb{F}_q$-doğrusal ve birebirdir. Dış kodun $q^{mK}$ kelimesi vardır, dolayısıyla görüntünün boyutu $Km$'dir. $c \ne 0$ olsun. O zaman $c_i$ harflerinin en az $D$ tanesi sıfırdan farklıdır. Bunların her biri için $\varphi(c_i)$, iç kodun sıfırdan farklı bir kelimesidir ve ağırlığı en az $d$'dir. Demek ki bütün kelimenin ağırlığı en az $dD$'dir.
:::

::: lean thm:rsb-concatenated
:::

En küçük uzaklık $dD$'den büyük olabilir. $\operatorname{RS}_8[7, 3, 5]$ ve $\mathbb{F}_2$ üzerindeki aşikâr $[3, 3, 1]$ iç kodu için sınır 5'tir ve `TestConcat`, $[21, 9]$ kodu için $d = 6$ bulur.

::: algorithm alg:rsb-concat (Zincirleme kodla kodlama)
1. girdi: $m_0, \dots, m_{K-1} \in \mathbb{F}_{q^m}$ iletisi, dış kodun noktaları ve iç kodun $m \times n$ boyutlu bir $A$ üreteç matrisi
2. @alg:rsb-encode ile $c \leftarrow$ dış kod kelimesi
3. $i = 1, \dots, N$ için: $c_i$'yi $\beta_1, \dots, \beta_m$ tabanında $c_i = \sum_s z_s \beta_s$ olarak yazın ve $z A$ satırını yazdırın
:::

::: lean alg:rsb-concat
:::

Programda $q$ bir $p$ asalıdır ve taban $1, x, \dots, x^{m-1}$'dir. O zaman bir cisim elemanı, $p$ tabanındaki basamakları koordinatlar olan bir sayıdır.

```go file=examples/D5/rs/rs.go region=concat
for _, s := range Encode(f, a, Ones(len(a)), message) {
    block := make([]int, len(inner[0]))
    for _, row := range inner {
        for i, x := range row {
            block[i] = (block[i] + s%p*x) % p
        }
        s /= p
    }
    word = append(word, block...)
}
```

## Uzun kodların içinde kısa kodlar

G. D. Forney zincirlemeyi şu problemi düşünerek tanıttı: oranı kapasiteye yakın olan ve çözücüsü çok yavaş olmayan kodlar bulmak [@forney1966]. Uzunluğu yaklaşık $\log N$ olan bir iç kod alın. Bu kod o kadar kısadır ki hem iyi bir kod aramak hem de bir tabloyla en yakın kod kelimesine çözmek, $N$'ye göre polinom zaman alır. Dış kod bir Reed-Solomon kodudur. İç çözücünün yanlış bulduğu az sayıda harfi düzeltir ve Bölüm 8 onu hızlı çözer.

Aynı plan, uzaklığı iyi olan uzun kodlar verir.

::: proposition prop:rsb-zyablov (Zyablov sınırı) {lean="none: rests on thm:cbd-varshamov"}
$q$ bir asal kuvveti, $\theta = 1 - 1/q$ ve $0 < \delta < \theta$ olsun. $h_q^{-1}$, $h_q$'nun $[0, \theta]$ üzerindeki tersi olsun. $0 < r < 1 - h_q(\delta)$ olan her $r$ ve her $\varepsilon > 0$ için, $\mathbb{F}_q$ üzerinde, uzunluğu keyfî büyük, göreli uzaklığı en az $\delta - \varepsilon$ ve oranı en az aşağıdaki sayı olan zincirleme kodlar vardır:
$$ r \Bigl( 1 - \frac{\delta}{h_q^{-1}(1 - r)} \Bigr) - \varepsilon . $$ {#eq:rsb-zyablov}
:::

Yalnızca fikri veriyoruz. Entropi fonksiyonu ve tersi, @def:chan-entropy ve @prop:chan-entropy-increasing içindekilerdir. @thm:cbd-asymptotic gereğince oranı $r$'ye ve göreli uzaklığı $h_q^{-1}(1 - r)$'ye yakın iç kodlar vardır. Oranı $R$ olan bir dış Reed-Solomon kodunun göreli uzaklığı $1 - R$'den büyüktür. $R$'yi, $(1 - R) \, h_q^{-1}(1 - r)$ çarpımı $\delta$ olacak biçimde seçin. $r$'nin en iyi seçimi Zyablov sınırını verir [@zyablov1971]. Tam bir ispat [@roth2006] içindedir.

$q = 2$ ve $\delta = 0.1$ için en iyi değer, $r$ yaklaşık $0.318$ iken $0.142$'dir. Gilbert-Varshamov sınırı $1 - h(0.1) = 0.531$ oranının güvencesini verir. Demek ki orandan kaybederiz, ama kodu polinom zamanda kurabiliriz.

## Justesen kodları

İç kod için tablo araması bir formül değildir. 1972'de J. Justesen aramadan kaçındı. Her konum için, çoğu iyi olan bir kod listesinden, farklı bir iç kod aldı [@justesen1972].

::: proposition prop:rsb-justesen (Justesen kodları) {lean="none: needs the ensemble of inner codes of Justesen and entropy estimates for binomial sums; the proof is long"}
$0 < R < 1/2$ olsun. Açık formüllerle verilen, uzunlukları sonsuza ıraksayan ve oranları $R$'ye yakınsayan ikili doğrusal $C_1, C_2, \dots$ kodları vardır. Her $\varepsilon > 0$ için, sonlu sayıda kod dışında hepsinin göreli uzaklığı en az şudur:
$$ (1 - 2R) \, h^{-1}(1/2) - \varepsilon , \qquad h^{-1}(1/2) = 0.1100\ldots $$ {#eq:rsb-justesen}
Demek ki bu kodlar, bir indisten itibaren, [[asymptotically-good-codes|asimptotik olarak iyi bir aile]] oluşturur.
:::

*Fikir.* $\alpha$, $\mathbb{F}_{2^m}^\times$ grubunu üretsin ve $N = 2^m - 1$ olsun. Dış kod, $K/N$ değeri $2R$'ye yakın olan $\operatorname{RS}_{2^m}[N, K]$'dir. $i$ numaralı iç kod,
$$ \{ (x, \alpha^i x) : x \in \mathbb{F}_{2^m} \} \qquad (0 \le i < N) , $$ {#eq:rsb-wozencraft}
kümesinin ikili bir $[2m, m]$ kodu olarak okunmasıdır. Bu kod listesine Wozencraft topluluğu denir. Sıfırdan farklı bir $(x, y)$ ikilisi kodların en çok birindedir, çünkü $x \ne 0$ ve $y$, $\alpha^i = y/x$'i belirler. Uzunluğu $2m$ ve ağırlığı en çok $2m\omega$ olan ikili kelimelerin sayısı en çok $2^{2m h(\omega)}$'dır (@thm:chan-ball-entropy). $\omega < h^{-1}(1/2)$ için bu sayının $N$'ye oranı 0'a yakınsar. Demek ki iç kodların hemen hemen hepsinin göreli uzaklığı $\omega$'dan büyüktür. Sıfırdan farklı bir kod kelimesinin $N - K$'den çok sıfırdan farklı bloğu vardır ve bunların neredeyse hepsinde en az $2m\omega$ tane 1 bulunur. @exr:rsb-wozencraft bunu kesinleştirir.

Justesen'in kodları, açık bir kuruluşu olan ilk asimptotik olarak iyi kodlar arasındaydı. Bölüm 4'ün rastgele kodları daha iyidir, ama orada yalnızca var olduklarını biliriz.

## İç çözücüden listeler {#sec:rsb-link-d16}

İç çözücü birden çok cevap verebilir. Her blok için kısa bir liste döndürürse dış çözücü, listelerin birçoğuyla uyuşan bütün kod kelimelerini bulmalıdır. Bölüm 13, Reed-Solomon kodları için böyle çözücüler verir. D16, rastgele görünen nesneler, örneğin rastgelelik çıkarıcıları kurmak için zincirleme kodları listeyle çözmeyle birlikte kullanır.

::: check chk:rsb-concatenation
1. $\operatorname{RS}_4[4, 2]$ ile ikili $[3, 2, 2]$ kodunun zincirlenmesinin parametrelerini ve uzaklık sınırını bulun.
2. @def:rsb-concatenated içinde $\varphi$ neden $\mathbb{F}_q$-doğrusal olmalıdır? Birebir örten herhangi bir dönüşüm için ne doğru kalır?
3. $R = 1/4$ için @eq:rsb-justesen sınırının $\varepsilon \to 0$ iken limitini hesaplayın.
:::
