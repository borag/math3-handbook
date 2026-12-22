---
title: "Yoğunluk teoremi"
source: content/F6-category-theory/11-kan-extensions/05-kan-density.md
source_hash: "df9af634"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım her ön demetin temsil edilebilir ön demetlerin bir kolimiti olduğunu gösterir. O zaman küçük bir kategori üzerindeki bir funktör, Yoneda gömmesi boyunca bütün ön demetlere genişler ve genişleme bir sol eşleniktir.

## Temsil edilebilir ön demetlerin kolimiti olarak ön demetler

$\mathcal{C}$ küçük, $P$ de $\mathcal{C}$ üzerinde bir ön demet olsun (@def:yon-presheaf). $\pi \colon \operatorname{el}(P) \to \mathcal{C}$, elemanlar kategorisinden (@def:yon-elements) çıkan $(c, p) \mapsto c$ izdüşümü olsun. Her $(c, p)$ nesnesi için Yoneda lemması (@thm:yon-lemma), $f \colon x \to c$ için $\hat{p}_x(f) = P(f)(p)$ olan $\hat{p} \colon \mathsf{y}(c) \Rightarrow P$ dönüşümünü verir. $f \colon (c', p') \to (c, p)$, $\operatorname{el}(P)$'nin bir morfizması olsun, yani $P(f)(p) = p'$. $g \colon x \to c'$ için
$$ \hat{p}_x(f \circ g) = P(g)(P(f)(p)) = P(g)(p') = \hat{p}'_x(g) . $$
Demek ki $\hat{p} \circ \mathsf{y}(f) = \hat{p}'$ olur ve $\hat{p}$ dönüşümleri $\mathsf{y} \circ \pi$ üzerinde tepe nesnesi $P$ olan bir kokoni oluşturur.

::: theorem thm:kan-density (Yoğunluk teoremi)
$\mathcal{C}$ küçük, $P$ de $\mathcal{C}$ üzerinde bir ön demet olsun. $(\hat{p})$ kokonisi bir kolimit kokonisidir, dolayısıyla
$$ P \cong \operatorname{colim}_{(c, p) \in \operatorname{el}(P)} \mathsf{y}(c) . $$ {#eq:kan-density}
Her ön demet, temsil edilebilir ön demetlerin bir kolimitidir.
:::

::: proof
@thm:lim-pointwise teoreminin duali gereğince kolimiti her $x$ nesnesinde kontrol etmek yeterlidir. @prop:lim-set gereğince $\mathsf{y}(c)(x) = \mathcal{C}(x, c)$ kümelerinin kolimiti, $f \colon x \to c$ olan $[(c, p), f]$ ikililerinin, her $f \colon (c', p') \to (c, p)$ morfizması için $[(c', p'), g] \sim [(c, p), f \circ g]$'nin ürettiği bağıntı farkıyla kümesidir. Kokoni, $[(c, p), f]$'yi $P(f)(p)$'ye gönderir. $\operatorname{el}(P)$'nin $f \colon (x, P(f)(p)) \to (c, p)$ morfizması $[(x, P(f)(p)), 1_x] \sim [(c, p), f]$ verir. Demek ki her sınıf, fonksiyonun $q$'ya gönderdiği bir $[(x, q), 1_x]$ ikilisi içerir. Görüntüsü $q$ olan iki sınıfın ikisi de $[(x, q), 1_x]$'i içerir, dolayısıyla eşittirler ve fonksiyon birebir örtendir.
:::

::: lean thm:kan-density
:::

Bu sonuca **yoğunluk teoremi** (density theorem) denir: her ön demet onlardan yapıştırıldığı için temsil edilebilir ön demetler yoğundur. @fig:kan-density içindeki resim $\mathsf{2}$ üzerindeki bir ön demet için kolimiti hesaplar.

::: figure fig:kan-density {fig=f6-kan-density width=0.95}
$\mathsf{2}$ kategorisi üzerindeki bir $P$ ön demeti, temsil edilebilir ön demetlerin bir kolimiti olarak. Solda: $u \colon 0 \to 1$ morfizması için $P(1) = \{a\}$, $P(0) = \{b, c\}$ ve $P(u)(a) = b$ olan $P$ ön demetinin $\operatorname{el}(P)$ elemanlar kategorisi. Nesneleri $(0, b)$, $(0, c)$ ve $(1, a)$'dır ve birim olmayan bir morfizması vardır: $u \colon (0, b) \to (1, a)$. Sağda: $\operatorname{el}(P)$'nin her nesnesi için bir tane olmak üzere $\mathsf{y}(0)$, $\mathsf{y}(0)$ ve $\mathsf{y}(1)$ temsil edilebilir ön demetleri. $\mathsf{y}(0)$'ın $(0, b)$'deki kopyası $\mathsf{y}(1)$'e $\mathsf{y}(u)$ boyunca yapıştırılır, $(0, c)$'deki kopyası ayrı kalır. Program kolimiti her nesnede hesaplar ve $0$'da $2$ eleman, $1$'de $1$ eleman bulur.
:::

Üç örnek aşağıdadır.

1. *$\mathsf{2}$ üzerindeki ön demetler.* $\mathsf{2}$ üzerindeki bir ön demet bir $P(1) \to P(0)$ fonksiyonudur. @fig:kan-density içindeki gibi, $P(1)$'in her elemanı için $\mathsf{y}(1)$'in bir kopyasından ve $P(0)$'ın her elemanı için $\mathsf{y}(0)$'ın bir kopyasından yapıştırılır.
2. *Çizgeler.* $s, t \colon 0 \to 1$ iki morfizması olan kategori için ön demetler yönlü çizgelerdir. Temsil edilebilir $\mathsf{y}(0)$ tek bir köşedir, $\mathsf{y}(1)$ ise iki farklı ucu olan tek bir ayrıttır. Teorem her çizgeyi, her köşe için bir köşeden ve her ayrıt için bir ayrıttan, kaynak ve hedef fonksiyonları boyunca yapıştırarak kurar.
3. *Gruplar.* Bir $G$ grubu için $\mathsf{B}G$ üzerindeki bir ön demet bir $X$ sağ $G$-kümesidir ve $\mathsf{y}(\ast)$, kendi üzerinde sağdan etki eden $G$'dir. $\operatorname{el}(X)$'in bir nesnesi bir $x$ elemanıdır ve bir $x' \to x$ morfizması $x g = x'$ olan bir $g$'dir. Demek ki $X$, her eleman için $G$'nin bir kopyasından yapıştırılır ve bir $x G$ yörüngesi, $x$'in sabitleyeni farkıyla $G$'dir.

## Yoneda gömmesi boyunca genişletme

::: theorem thm:kan-yoneda-extension (Yoneda gömmesi boyunca genişletme)
$\mathcal{C}$ küçük, $\mathcal{E}$ yerel olarak küçük ve kotam, $F \colon \mathcal{C} \to \mathcal{E}$ de bir funktör olsun.

1. $\operatorname{Lan}_{\mathsf{y}} F$ sol Kan genişlemesi vardır, noktasaldır ve
$$ (\operatorname{Lan}_{\mathsf{y}} F)(P) = \operatorname{colim}_{(c, p) \in \operatorname{el}(P)} F(c) . $$ {#eq:kan-realization}
Birimi $F \Rightarrow (\operatorname{Lan}_{\mathsf{y}} F) \circ \mathsf{y}$ bir izomorfizmadır.
2. $\operatorname{Lan}_{\mathsf{y}} F$ funktörü, $R(e) = \mathcal{E}(F(-), e)$ olan $R \colon \mathcal{E} \to [\mathcal{C}^{\mathrm{op}}, \mathsf{Set}]$'in sol eşleniğidir.
3. $L \circ \mathsf{y} \cong F$ olan ve kolimitleri koruyan her $L \colon [\mathcal{C}^{\mathrm{op}}, \mathsf{Set}] \to \mathcal{E}$ funktörü $\operatorname{Lan}_{\mathsf{y}} F$'ye izomorftur.
:::

::: proof
$(\mathsf{y} \downarrow P)$'nin bir nesnesi, $a \colon \mathsf{y}(c) \Rightarrow P$ olan bir $(c, a)$ ikilisidir. Yoneda lemması gereğince tek bir $p \in P(c)$ için $a = \hat{p}$'dir. Bir $(c, \hat{p}) \to (c', \hat{p}')$ morfizması, $\hat{p}' \circ \mathsf{y}(f) = \hat{p}$, yani $P(f)(p') = p$ olan bir $f \colon c \to c'$'dir. Demek ki $\mathcal{C}$ üzerinde $(\mathsf{y} \downarrow P) \cong \operatorname{el}(P)$ olur. $\operatorname{el}(P)$ kategorisi küçüktür, dolayısıyla kolimit vardır ve @thm:kan-pointwise 1. maddeyi verir. $\mathsf{y}$ tam sadık olduğundan (@thm:yon-embedding), @sec:kan-pointwise gereğince birim bir izomorfizmadır.

Madde 2 için, @eq:kan-realization kolimitinden $e$'ye bir morfizma bir kokonidir, yani $F(c) \to e$ morfizmalarından, dolayısıyla $R(e)(c)$'nin elemanlarından oluşan bir ailedir. Kokoni koşulu bu ailenin bir $P \Rightarrow R(e)$ doğal dönüşümü olduğunu söyler; ayrıntıları @exr:kan-yoneda-unique kontrol eder.

Madde 3 için $P$'yi @eq:kan-density kolimiti olarak yazın. O zaman $L(P) \cong \operatorname{colim} L(\mathsf{y}(c)) \cong \operatorname{colim} F(c)$ olur ve bu izomorfizmalar $P$'de doğaldır.
:::

::: lean thm:kan-yoneda-extension
:::

Madde 3, $[\mathcal{C}^{\mathrm{op}}, \mathsf{Set}]$'in $\mathcal{C}$'nin serbest kotamlaması olduğunu söyler: ondan çıkan ve kolimitleri koruyan bir funktör, temsil edilebilir ön demetler üzerindeki değerleriyle belirlenir. @fig:kan-yoneda-extension içindeki resim bir genişlemeyi hesaplar.

::: figure fig:kan-yoneda-extension {fig=f6-kan-yoneda-extension width=0.95}
$s, t \colon 0 \to 1$ iki morfizması olan kategori için Yoneda gömmesi boyunca genişletme. Solda: bu kategori üzerindeki bir $P$ ön demeti; köşeleri $P(0)$, ayrıtları $P(1)$ olan ve her ayrıtın kaynağını ve hedefini $P(s)$ ve $P(t)$ fonksiyonlarının verdiği yönlü bir çizgedir. Üçgenin $3$ köşesi ve $3$ ayrıtı vardır. Sağda: $F$ funktörü $0$'ı bir noktaya, $1$'i $[0, 1]$ aralığına, $s$ ve $t$'yi de onun iki ucuna gönderir. O zaman $\operatorname{Lan}_{\mathsf{y}} F$, her ayrıt için bir aralığı, ayrıtın iki köşesinin noktalarına yapıştırır ve üçgeni bir çembere gönderir. Program üçgenin, $6$ nesnesi ve birim olmayan $6$ morfizması bulunan elemanlar kategorisini kurar. Yapıştırılan uzayın bağlantılı olduğunu, Euler karakteristiğinin $0$ olduğunu ve her noktada iki aralık ucu bulunduğunu kontrol eder.
:::

Üç örnek aşağıdadır.

1. *Birim funktör.* $F = \mathsf{y}$ için @eq:kan-realization kolimiti, @thm:kan-density gereğince $P$'dir. Demek ki $\operatorname{Lan}_{\mathsf{y}} \mathsf{y}$ birim funktördür ve $R(Q)(c) = \operatorname{Nat}(\mathsf{y}(c), Q) \cong Q(c)$ olduğundan $R$ de birim funktördür.
2. *Çizgeler ve uzaylar.* @fig:kan-yoneda-extension içindeki $F$ için $\operatorname{Lan}_{\mathsf{y}} F$, bir çizgeyi, her köşe için bir noktası ve her ayrıt için bir aralığı olan uzaya gönderir. $R$ sağ eşleniği bir $X$ uzayını, köşeleri $X$'in noktaları, ayrıtları $[0, 1] \to X$ yolları olan çizgeye gönderir.
3. *Simpleksel kümeler.* $\mathcal{C}$, nesneleri $[n] = \{0 < 1 < \dots < n\}$ zincirleri, morfizmaları monoton fonksiyonlar olan simpleks kategorisi olsun. Ön demetleri simpleksel kümelerdir. $F([n])$ standart $n$-simpleks olduğunda $\operatorname{Lan}_{\mathsf{y}} F$ geometrik gerçeklemedir ve $R$, bir uzayın tekil kompleksidir. $F([n])$, bir kategori olarak $[n]$ zinciri olduğunda $R$, küçük bir kategoriyi sinirine gönderir.

Sinir, G5'in simpleksel yöntemlerinin başlangıç noktasıdır.

::: check chk:kan-density
1. $P$, $\mathsf{2}$ üzerinde $P(1) = \{a, a'\}$ ve $P(0) = \{b\}$ olan ön demet olsun. $\operatorname{el}(P)$'nin nesnelerini ve birim olmayan morfizmalarını listeleyin.
2. $P$, yalnız bir köşesi ve bir ilmeği olan çizge olsun. @fig:kan-yoneda-extension içindeki $F$ için $(\operatorname{Lan}_{\mathsf{y}} F)(P)$'yi açıklayın.
3. @fig:kan-yoneda-extension içindeki $F$ çizge funktörü için, $R(X)$'in bir $x$ köşesinden kendisine giden ayrıtlarını açıklayın.
:::
