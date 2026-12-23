---
title: "Tablolar"
source: content/A10-homological-algebra/10-grothendieck-spectral-sequence/05-grss-tables.md
source_hash: "0aba666b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Aralarında asal mertebeler

::: proposition prop:grss-coprime (Aralarında asal mertebeler) {lean="none: the statement uses the Lyndon Hochschild Serre spectral sequence, which Mathlib does not have"}
$N$ ve $Q = G/N$, mertebeleri aralarında asal olan sonlu gruplar olsun. Her $A$ $G$-modülü ve her $n \geq 1$ için parçalanan şu tam dizi vardır:
$$ 0 \to H^n(Q, A^N) \xrightarrow{\ \operatorname{inf}\ } H^n(G, A) \xrightarrow{\ \operatorname{res}\ } H^n(N, A)^Q \to 0 . $$ {#eq:grss-coprime}
:::

@exr:grss-coprime ispatı ister: sayfanın içi $0$'dır ve sol kenardan alt kenara giden hiçbir diferansiyel sıfırdan farklı olamaz. $G = S_3$ ve $A = \mathbb{Z}$ için bu, @ex:grss-opening içindeki tablonun son satırının $H^n(S_3, \mathbb{Z})$ olduğunu ispatlar. @fig:grss-s3 sayfayı gösterir.

::: figure fig:grss-s3 {fig=a10-grss-s3 width=0.95}
$A = \mathbb{Z}$ ile $S_3$ içindeki $C_3$ için ikinci sayfa. Noktalar $0$'dır. Bir $p + q = n$ köşegenindeki gruplar $H^n(S_3, \mathbb{Z})$'yi verir. Gri köşegenin toplam derecesi $4$, mertebesi $6$'dır.
:::

::: example ex:grss-dihedral (Dihedral gruplar)
$\ell$, tek sayı olan bir asal sayı olsun ve $D_\ell$, $\ell$ köşeli düzgün bir çokgenin simetrilerinin, mertebesi $2\ell$ olan grubu olsun. Dönmeleri $N = C_\ell$'yi oluşturur ve bir yansıma $N$ üzerinde $s \mapsto s^{-1}$ ile etki eder. $S_3 = D_3$'teki gibi bir yansıma $H^{2k}(C_\ell, \mathbb{Z}) = \mathbb{Z}/\ell$ üzerinde $(-1)^k$ ile etki eder. Demek ki $n \geq 1$ için
$$ H^n(D_\ell, \mathbb{Z}) \cong \begin{cases} \mathbb{Z}/2\ell & \text{şu durumda: } n \equiv 0 \pmod 4 , \\ \mathbb{Z}/2 & \text{şu durumda: } n \equiv 2 \pmod 4 , \\ 0 & \text{şu durumda: } n \text{ tek sayı} . \end{cases} $$ {#eq:grss-dihedral}
Bilgisayar, mertebeleri aralarında asal olan devirli bir normal alt grup ve devirli bir bölüm grubu için böyle tablolar yapabilir. `examples/A10/grss/lhs.go` içindeki `Page` fonksiyonu bunu bölüm grubunun her etkisi için yapar ve testi sonucu bar kompleksiyle karşılaştırır.
:::

## Bir genişlemenin ilk diferansiyeli

Mertebeler aralarında asal değilse diferansiyeller önemlidir. $N$ değişmeli olsun. O zaman $Q$, $x$'in üzerindeki $g \in G$ için $xn = gng^{-1}$ ile $N$ üzerinde etki eder ve $G$, $N$'nin $Q$ ile bir genişlemesidir. @thm:grco-extensions gereğince bir $c \in H^2(Q, N)$ sınıfı vardır. $Q$-modüllerinin bir $\varphi\colon N \to A$ homomorfizması bir $\varphi_\ast c \in H^2(Q, A)$ sınıfı verir.

::: proposition prop:grss-transgression (Bir genişlemenin transgresyonu) {lean="none: the statement uses the Lyndon Hochschild Serre spectral sequence, which Mathlib does not have"}
$N$ değişmeli olsun ve $A$ bir $Q$-modülü olsun. $d_2\colon H^1(N, A)^Q \to H^2(Q, A)$ transgresyonu şu dönüşümdür:
$$ \operatorname{Hom}_Q(N, A) \to H^2(Q, A) , \qquad \varphi \mapsto -\varphi_\ast c . $$ {#eq:grss-transgression}
:::

@exr:grss-transgression ispata götürür. $\varphi_\ast c \neq 0$ olan bir $\varphi$ homomorfizması hayatta kalmaz. Bu, $\varphi$'nin $G$ üzerindeki çaprazlanmış bir homomorfizmanın kısıtlaması olmadığı anlamına gelir (@fig:grss-transgression).

::: figure fig:grss-transgression {fig=a10-grss-transgression width=0.95}
$A = \mathbb{F}_2$ ile, mertebesi $4$ olan bir grubun içindeki $C_2$ için transgresyon. Her konum $\mathbb{F}_2$'dir. Sol: $C_4$ için $c$ sınıfı $0$ değildir ve her ok bir $d_2$ izomorfizmasıdır. İçi dolu konumlar hayatta kalır. Sağ: $C_2 \times C_2$ için bütün diferansiyeller $0$'dır.
:::

::: example ex:grss-order-four (Mertebesi dört olan iki grup)
$N = C_2$, $Q = C_2$ olan $G$'nin bir alt grubu ve $A = \mathbb{F}_2$ olsun. İki durumda da bütün $E_2^{p,q}$'lar $\mathbb{F}_2$'dir. Tek bir $\varphi \neq 0$ homomorfizması vardır ve $H^2(Q, \mathbb{F}_2) = \mathbb{F}_2$'dir.

*$C_4$ grubu.* $N$ üzerinde parçalanmaz, dolayısıyla $c \neq 0$ ve $d_2\varphi = -\varphi_\ast c \neq 0$'dır. Demek ki $(0, 1)$ konumu ve $(2, 0)$ konumu $3$. sayfada $0$'dır. Spektral dizinin çarpımları vardır; bunlar $2$. sayfada, işaret farkıyla, kup çarpımlarıdır [@hochschildserre1953]. Bunu ispatsız kullanıyoruz. Burada $x$, $(1, 0)$'da, $t = \varphi$, $(0, 1)$'de ve $d_2t = x^2$ olmak üzere $E_2 = \mathbb{F}_2[x] \otimes \mathbb{F}_2[t]$'dir. @eq:spsq-leibniz gereğince bu tek değer ötekilerin hepsini belirler: $d_2(x^pt^q) = q\,x^{p+2}t^{q-1}$. Demek ki $d_2\colon E_2^{p,q} \to E_2^{p+2,q-1}$, tek sayı olan $q$ için bir izomorfizmadır, çift sayı olan $q$ için $0$'dır. Yalnızca, $q$ çift sayı olmak üzere, $(0, q)$ ve $(1, q)$ konumları hayatta kalır. Bu, $H^n(C_4, \mathbb{F}_2) \cong \mathbb{F}_2$ ile uyumlu olarak, her toplam derecede tek bir konumdur.

*$C_2 \times C_2$ grubu.* Şimdi $c = 0$'dır. Künneth teoremi gereğince $\dim H^n(G, \mathbb{F}_2) = n + 1$'dir. Bu, $p + q = n$ olan konumların sayısıdır, dolayısıyla bütün diferansiyeller $0$'dır.
:::

## Limitten geriye sayfaya

Bilinen bir limiti $Q$ hakkında bilgi edinmek için de kullanabiliriz.

::: example ex:grss-periodic (Sonsuz devirli grup)
$m \geq 2$ ile $G = \mathbb{Z}$, $N = m\mathbb{Z}$ ve $Q = C_m$ olsun ve $A$ bir $C_m$-modülü olsun. $G$ ve $N$ grupları serbesttir, dolayısıyla kohomolojileri $2$ derecesinden itibaren $0$'dır. $N$ merkezî olduğundan @thm:grco-free ve @prop:grss-action-rows gereğince hem $H^0(N, A) = A$ hem $H^1(N, A) = \operatorname{Hom}(m\mathbb{Z}, A) \cong A$, $A$ modülüdür. Demek ki sayfanın eşit iki $H^p(C_m, A)$ satırı vardır. @prop:spsq-two-rows önermesinin uzun tam dizisi şudur:
$$ \cdots \to H^{n}(\mathbb{Z}, A) \to H^{n-1}(C_m, A) \xrightarrow{\ d_2\ } H^{n+1}(C_m, A) \to H^{n+1}(\mathbb{Z}, A) \to \cdots . $$
$n \geq 2$ için dıştaki gruplar $0$'dır ve $d_2$ bir izomorfizmadır. $n = 1$ için örtendir. Demek ki $C_m$'nin kohomolojisi pozitif derecelerde $2$ periyotludur ve bunu periyodik çözülüm olmadan bulduk.
:::

::: check chk:grss-tables
1. $G = D_\ell$, @ex:grss-dihedral örneğindeki gibi olsun. $n \leq 4$ için $H^n(D_\ell, \mathbb{F}_\ell)$'yi bulun. (Bir yansıma $H^q(C_\ell, \mathbb{F}_\ell) \cong \mathbb{F}_\ell$ üzerinde $q = 1, 2$ için $-1$ olarak, $q = 3, 4$ için $1$ olarak etki eder.)
2. $G$, $N$ ve $Q$'nun bir yarı direkt çarpımı ise @prop:grss-transgression içinde neden $d_2\varphi = 0$'dır?
3. $H^1(C_m, \mathbb{Z}) = 0$'dan ve $H^2(C_m, \mathbb{Z})$'den $H^n(C_m, \mathbb{Z})$'yi bulmak için @ex:grss-periodic örneğini $A = \mathbb{Z}$ ile kullanın.
:::
