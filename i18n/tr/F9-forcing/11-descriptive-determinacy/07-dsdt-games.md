---
title: Sonsuz oyunlar
source: content/F9-forcing/11-descriptive-determinacy/07-dsdt-games.md
source_hash: "e8cf3f43"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Şimdi Kısım 11.1'deki sözleri kesin hâle getiriyoruz. @thm:dsdt-gale-stewart dâhil oraya kadar bu kısım ZF içinde çalışır.

## Stratejiler

::: definition def:dsdt-strategy (Oyunlar ve stratejiler)
$X$ boş olmayan bir küme ve $A \subseteq X^\omega$ olsun. $G_X(A)$ ile gösterilen **sonsuz oyun**da (infinite game) iki oyuncu sırayla $X$'in elemanlarını seçer: I. oyuncu $x_0$'ı seçer, II. oyuncu $x_1$'i seçer, I. oyuncu $x_2$'yi seçer ve bu böyle sürer. $x = (x_0, x_1, x_2, \dots)$ dizisine *oynanış* denir. $x \in A$ ise oynanışı I. oyuncu kazanır, $x \notin A$ ise II kazanır. $X = \omega$ için $G(A)$ yazarız.

I'in bir *stratejisi*, çift uzunluktaki sonlu dizilerden $X$'e giden bir $\tau$ fonksiyonudur. Bütün $k$'ler için $x_{2k} = \tau(x \restriction 2k)$ ise oynanış $\tau$'ya *uyar*. II'nin bir stratejisi, tek uzunluktaki sonlu dizilerden $X$'e giden bir $\rho$ fonksiyonudur ve bütün $k$'ler için $x_{2k + 1} = \rho(x \restriction (2k + 1))$ ise oynanış $\rho$'ya uyar. Oyuncusu, kendisine uyan her oynanışı kazanan bir stratejiye **kazanma stratejisi** (winning strategy) denir. Oyunculardan birinin kazanma stratejisi varsa oyuna **belirlenmiş oyun** (determined game) denir.
:::

Şimdiye kadar $G$ harfi bir jenerik filtreydi ve $M[G]$ içinde hâlâ öyledir. Buradan itibaren $G(A)$ bir oyundur. Sonlu dizilere *konum* da denir.

Her iki oyuncunun da kazanma stratejisinin olması olanaksızdır: her ikisine de uyan bir oynanış vardır ve onu yalnız bir oyuncu kazanır. Demek ki “I'in kazanma stratejisi yoktur” önermesi “II'nin kazanma stratejisi vardır” önermesinden çıkar. Karşıtı, belirlenmişlik sorusudur.

Bir hamle yasaksa ilk yasak hamleyi yapan oyuncu kaybeder. Bunu $A$'nın içine koyarız.

## Açık oyunlar

$X^\omega$ kümesinin topolojisi, $X = \omega$ için olduğu gibi, $[p] = \{x : p \subseteq x\}$ temel açık kümeleriyle verilir. I. oyuncu, açık bir $A$ kümesiyle oynanan bir oyunu $[p] \subseteq A$ olan bir $p$ konumuna ulaşırsa kazanır. Demek ki kazandığı her oynanış sonlu sayıda hamleden sonra kazanılmıştır. Bu, sondan geriye doğru gitmek için yeterlidir, ama adımlar artık ordinallerle sayılır.

::: theorem thm:dsdt-gale-stewart (Gale ve Stewart)
$X$ iyi sıralaması olan bir küme, $A \subseteq X^\omega$ da açık veya kapalı olsun. O zaman $G_X(A)$ belirlenmiştir. Bu, ZF'nin bir teoremidir.
:::

::: proof
$A$ açık olsun. Ordinaller üzerinde özyinelemeyle konumlardan oluşan $W_\alpha$ kümelerini tanımlarız. $W_0$, $[p] \subseteq A$ olan $p$ konumlarının kümesi olsun. $\alpha > 0$ için $W_{< \alpha} = \bigcup_{\beta < \alpha} W_\beta$ olsun. Bir $p$ konumu şu durumlarda $W_\alpha$ içindedir:

- $p \in W_{< \alpha}$ ise, veya
- $p$ konumunda hamle sırası I'de ise ve en az bir $m \in X$ için $p^\frown m \in W_{< \alpha}$ ise, veya
- $p$ konumunda hamle sırası II'de ise ve bütün $m \in X$ için $p^\frown m \in W_{< \alpha}$ ise.

$W = \bigcup_\alpha W_\alpha$ olsun. $p \in W$ konumunun *rankı*, $p \in W_\alpha$ olan en küçük $\alpha$'dır.

*Durum 1: $\emptyset \in W$.* I. oyuncu şöyle oynar: $W$'nin rankı pozitif olan bir konumunda, daha küçük bir ranka götüren en küçük hamleyi yapar. II'nin $W$ içindeki pozitif ranklı bir konumdan yaptığı her hamle de daha küçük bir ranka götürür. Demek ki ranklar, sonlu sayıda hamleden sonra rank $0$ olana kadar azalır. Bundan sonra ne olursa olsun oynanış $A$ içindedir. Demek ki I'in kazanma stratejisi vardır.

*Durum 2: $\emptyset \notin W$.* $p \notin W$ ise ve hamle sırası I'de ise bütün $p^\frown m$ konumları $W$'nin dışındadır. $p \notin W$ ise ve hamle sırası II'de ise en az bir $p^\frown m$ konumu $W$'nin dışındadır. Aksi hâlde her $p^\frown m$ konumunun bir rankı olurdu ve $p$, bütün bu ranklardan büyük olan her $\alpha$ için $W_\alpha$ içinde olurdu. Bu yüzden II her zaman $W$'nin dışında kalan en küçük hamleyi yapar. $x$ böyle bir oynanış olsun ve $x \in A$ olduğunu varsayalım. $A$ açık olduğundan en az bir $n$ için $[x \restriction n] \subseteq A$ olur, dolayısıyla $x \restriction n \in W_0$ olur. Bu bir çelişkidir. Demek ki II'nin kazanma stratejisi vardır.

*Kapalı kümeler.* $A$ kapalı ise II açık bir küme için oynar. İspatta oyuncuların yerlerini değiştiririz.
:::

Bu, **Gale-Stewart teoremi**dir (Gale-Stewart theorem). $X$'in iyi sıralaması en küçük iyi hamleyi seçer, bu yüzden seçim aksiyomuna ihtiyacımız yoktur.

::: example ex:dsdt-open-ranks (Sonsuz ranklı bir açık oyun)
I. oyuncu anlamı olmayan bir ilk hamle yapar. Sonra II bir $n$ sayısı söyler. I. oyuncu, sonraki $n$ hamlesinin her biri $1$ ise kazanır. II ne yaparsa yapsın, I bunu yapabilir. Ranklar nedir? @fig:dsdt-open-game bunları gösteriyor.

$r_k$, hamle sırasının I'de olduğu ve I'in hâlâ $k$ tane bir yazması gereken bir konumun rankı olsun. O zaman $r_0 = 0$ ve $r_1 = 1$ olur. $k \ge 2$ için I bir tane bir yazar, sonra II herhangi bir hamle yapar, sonra I'in $k - 1$ tane bire ihtiyacı kalır. Demek ki $r_k = r_{k - 1} + 2$ ve $k \ge 1$ için $r_k = 2k - 1$ olur. II'nin $n$'yi söylemesinden önceki konumda bütün $r_n$ sayıları ranktan küçük olmalıdır ve rank $\omega$'dır. Demek ki boş konumun rankı $\omega + 1$'dir.

$\omega$ rankı şunu söyler: sonlu sayıda hamleden sonra kazanacağım, ama II konuşmadan önce kaç hamle olduğunu kimse bilmez.
:::

::: figure fig:dsdt-open-game {fig=f9-dsdt-open-game width=0.95}
@ex:dsdt-open-ranks içindeki ranklar. Daire, hamle sırasının I'de olduğu bir konumdur, kare ise hamle sırasının II'de olduğu bir konumdur. I'in her iyi hamlesi ve II'nin her hamlesi rankı düşürür. $\omega$'dan II'nin hamlesi, sonsuz sayıdaki sonlu ranktan birine götürür.
:::

## Program olarak sonlu oyunlar

Her oynanışın uzunluğu $n$ ise ve sonlu sayıda hamle varsa ordinallere gerek yoktur.

::: algorithm alg:dsdt-finite-game (Geriye doğru tümevarımla kazanan)
*Girdi:* bir $n$ uzunluğu, olası hamlelerin $k$ sayısı, I için kazanan oynanışların bir kümesi ve bir $p$ konumu. *Çıktı:* $p$'den başlayarak kazanmayı garantileyebilen oyuncu.

1. $p$'nin uzunluğu $n$ ise bu oynanışı I'in kazanıp kazanmadığına bakın ve durun.
2. $P$, hamle sırası kendisinde olan oyuncu olsun. Her $m < k$ hamlesi için $p^\frown m$ konumundan kazananı bu algoritmayla bulun. Kazanan $P$ ise cevap $P$'dir ve dururuz.
3. Cevap öbür oyuncudur.
:::

```go file=examples/F9/games/games.go region=winner
if len(p) == g.N {
    if g.Win(p) {
        return I
    }
    return II
}
mover := Player(len(p) % 2)
for m := 0; m < g.K; m++ {
    if g.Winner(append(p, m)) == mover {
        return mover
    }
}
return 1 - mover
```

`Game` tipinde `N` uzunluğu, hamlelerin `K` sayısı ve `Win` fonksiyonu vardır. `append(p, m)` çağrısı hamleden sonraki konumu oluşturur. Kazandıran bir hamle bulan ilk oyuncu döngüyü bitirir. Aynı özyinelemeden bir strateji elde edilir: kazandığınız bir konuma götüren ilk hamleyi oynayın. Beş bitlik açılış oyununun $63$ konumu vardır ve bunların $30$ tanesini I kazanır. `examples/F9/games` paketinin testleri @ex:dsdt-table içindeki tabloyu kontrol eder ve stratejiyi öbür oyuncunun olası her hamle dizisine karşı oynatır.

## Belirlenmiş olmayan bir oyun

::: proposition prop:dsdt-undetermined (Seçim, belirlenmemiş bir oyun verir)
Seçim aksiyomunu varsayalım. O zaman öyle bir $A \subseteq \mathcal{N}$ kümesi vardır ki $G(A)$ belirlenmiş değildir.
:::

::: proof
Strateji, sayılabilir bir kümeden $\omega$'ya giden bir fonksiyondur. Demek ki her oyuncunun $2^{\aleph_0}$ stratejisi vardır. $\alpha < 2^{\aleph_0}$ için $(\tau_\alpha)$ ve $(\rho_\alpha)$, sırasıyla I'in ve II'nin stratejilerinin listeleri olsun. Bir oyuncunun verilen bir stratejisi için öbür oyuncunun hamleleri serbesttir ve farklı hamleler farklı oynanışlar verir. Demek ki her stratejiye $2^{\aleph_0}$ oynanış uyar.

$\alpha$ üzerinde özyinelemeyle iki oynanış seçeriz. $a_\alpha$, $\tau_\alpha$'ya uyan ve $\beta < \alpha$ olan bütün $b_\beta$'lardan farklı bir oynanış olsun. $b_\alpha$, $\rho_\alpha$'ya uyan ve $\beta \le \alpha$ olan bütün $a_\beta$'lardan farklı bir oynanış olsun. Bu mümkündür, çünkü $2^{\aleph_0}$'dan az sayıda oynanıştan kaçınmamız gerekir. $A = \{b_\alpha : \alpha < 2^{\aleph_0}\}$ olsun. Hiçbir $a_\alpha$, $A$ içinde değildir.

Demek ki $\tau_\alpha$ stratejisi kazanma stratejisi değildir, çünkü I, $a_\alpha$ oynanışını kaybeder. $\rho_\alpha$ stratejisi kazanma stratejisi değildir, çünkü II, $b_\alpha$ oynanışını kaybeder. Bunlar bütün stratejilerdir.
:::

Bu ispat $A$'nın bir tanımını vermez. $\mathbf{V} = \mathbf{L}$ ise seçimleri $<_{\mathbf{L}}$ sıralaması yapar ve o zaman düşük bir projektif düzeyden bir $A$ kümesi yeterlidir. Böyle bir varsayım olmadan $A$ ne kadar karmaşık olmalıdır?

::: check chk:dsdt-games
1. I. oyuncu $x_1 = x_0 + 1$ ise kazanıyor. Boş konumun rankı nedir? Kim kazanır?
2. $A \subseteq \mathcal{N}$ tek bir elemanı olan bir küme olsun. $G(A)$ oyununu hangi oyuncu kazanır? Stratejiyi verin.
3. @thm:dsdt-gale-stewart ispatının hangi adımında $A$'nın açık olduğunu kullanıyoruz? Sonsuz sayıda bir içeren dizilerin kümesi için bu adımda ne ters gider?
4. İki oyuncu, her oynanışın sonlu sayıda hamleden sonra bittiği ama uzunluk için bir sınırın olmadığı bir oyun oynuyor. Beraberlik yok. Oyunculardan birinin kazanma stratejisi var mıdır?
:::
