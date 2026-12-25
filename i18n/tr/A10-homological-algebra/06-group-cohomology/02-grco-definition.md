---
title: "Değişmezler ve türetilmiş funktörleri"
source: content/A10-homological-algebra/06-group-cohomology/02-grco-definition.md
source_hash: "03a27b6f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tanım

$G$ bir grup olsun. Bir *$G$-modülü*, üzerinde $G$'nin otomorfizmalarla etki ettiği bir $A$ değişmeli grubudur. Bu, elemanları $\sum n_g g$ sonlu toplamları olan $\mathbb{Z}[G]$ grup halkası üzerinde bir sol modülle aynı şeydir. $\operatorname{Hom}_{\mathbb{Z}[G]}$ ve $\otimes_{\mathbb{Z}[G]}$ için $\operatorname{Hom}_G$ ve $\otimes_G$ yazarız. $gn = n$ olan $\mathbb{Z}$ grubu *aşikâr modüldür*. $\varepsilon(g) = 1$ olan $\varepsilon\colon \mathbb{Z}[G] \to \mathbb{Z}$ homomorfizması genişletme dönüşümüdür. $I_G$ çekirdeği genişletme idealidir ve $g \neq 1$ olan $g - 1$ elemanları, bir değişmeli grup olarak $I_G$'nin bir tabanıdır.

Bir $A$ $G$-modülünün, üzerlerinde her $g \in G$'nin birim dönüşüm olarak etki ettiği bir en büyük alt modülü ve bir en büyük bölüm modülü vardır. Bunlar **değişmezler ve kodeğişmezler**dir (invariants, coinvariants):
$$ A^G = \{ a \in A : ga = a \text{ şu elemanların her biri için: } g \in G \} , \qquad A_G = A/I_GA . $$
$G$-modüllerinin bir $\mathbb{Z} \to A$ homomorfizması bir değişmezin seçimidir, dolayısıyla $A^G = \operatorname{Hom}_G(\mathbb{Z}, A)$'dır. Aynı biçimde $A_G = \mathbb{Z} \otimes_G A$'dır. Demek ki $A \mapsto A^G$ soldan tamdır ve $A \mapsto A_G$ sağdan tamdır.

::: definition def:grco-cohomology (Grup kohomolojisi)
$H^n(G, A)$ **grup kohomolojisi** (group cohomology), $A \mapsto A^G$'nin $G$-modülleri kategorisi üzerindeki $n$ dereceli sağ türetilmiş funktörünün $A$'daki değeridir.
:::

::: lean def:grco-cohomology
:::

::: definition def:grco-homology (Grup homolojisi)
$H_n(G, A)$ **grup homolojisi** (group homology), $A \mapsto A_G$'nin $n$ dereceli sol türetilmiş funktörünün $A$'daki değeridir.
:::

::: lean def:grco-homology
:::

Demek ki $H^0(G, A) = A^G$ ve $H_0(G, A) = A_G$'dir ve $G$-modüllerinin bir kısa tam dizisi ikisi için de uzun tam diziler verir. @def:exto-ext ve @def:exto-tor gereğince
$$ H^n(G, A) = \operatorname{Ext}^n_{\mathbb{Z}[G]}(\mathbb{Z}, A) , \qquad H_n(G, A) = \operatorname{Tor}_n^{\mathbb{Z}[G]}(\mathbb{Z}, A) . $$ {#eq:grco-ext}
Bu, yeni bir addan fazlasıdır. Ext ve Tor, birinci değişkenin bir çözülümüyle hesaplanabilir (@thm:exto-ext-balance, @thm:exto-tor-balance). $P \to \mathbb{Z}$, projektif $G$-modülleriyle bir çözülüm olsun. O zaman her $A$ için
$$ H^n(G, A) = H^n(\operatorname{Hom}_G(P, A)) , \qquad H_n(G, A) = H_n(P \otimes_G A) , $$ {#eq:grco-resolution}
burada $P$, $pg = g^{-1}p$ ile sağ modüllerin bir kompleksi olur. $\operatorname{Hom}_G(P, A)$'nın diferansiyeli $f \mapsto fd$'dir. Bölüm 1'deki Hom kompleksinin $n$ derecesinde $(-1)^{n+1}$ işareti vardır, ama çekirdekler ve görüntüler aynıdır. Yalnızca bağlantı dönüşümleri değişir. Bu bölümde $\delta$, diferansiyeli $f \mapsto fd$ olan komplekslerin bağlantı dönüşümüdür. $n$ derecesinde $(-1)^{n(n+1)/2}$ ile çarpma, türetilmiş funktörlere giden ve $\delta$'ya uyan izomorfizmadır (@eq:exto-epsilon).

## Bar çözülümü

Bütün gruplar için var olan bir çözülüm vardır. $F_n$, $G^{n+1}$ üzerindeki serbest Abel grubu olsun; $G$ onun üzerinde $g(g_0, \dots, g_n) = (gg_0, \dots, gg_n)$ ile etki eder. Şöyle koyun:
$$ d(g_0, \dots, g_n) = \sum_{i=0}^{n} (-1)^i (g_0, \dots, \widehat{g_i}, \dots, g_n) , $$ {#eq:grco-bar-homogeneous}
burada şapka, o elemanın atıldığı anlamına gelir. $\varepsilon\colon F_0 = \mathbb{Z}[G] \to \mathbb{Z}$ genişletme dönüşümü olsun. Ayrıca şöyle yazarız:
$$ [g_1 | g_2 | \cdots | g_n] = (1, \ g_1, \ g_1g_2, \ \dots, \ g_1g_2 \cdots g_n) \in F_n . $$
Bu, @fig:grco-bar içindeki resimdeki gibi, $1$'den başlayıp $g_1, g_2, \dots, g_n$ oklarını izleyen yoldur.

::: figure fig:grco-bar {fig=a10-grco-bar width=0.95}
$[g|h|k]$ elemanı, köşeleri $1$, $g$, $gh$, $ghk$ olan üç oklu bir yoldur. Diferansiyel her seferinde yalnız bir köşeyi atar. Birinci yüz $g$'den başlar, dolayısıyla $1$'den başlayan bir yolun $g$ katıdır. Ortadaki iki yüz iki oku birleştirir, son yüz ise bir oku düşürür.
:::

::: theorem thm:grco-bar (Bar çözülümü)
$\cdots \to F_2 \to F_1 \to F_0 \to \mathbb{Z} \to 0$ kompleksi tamdır ve $F_n$, tabanı bütün $[g_1 | \cdots | g_n]$'ler olan serbest bir $G$-modülüdür. Bu tabanda
$$ d[g_1 | \cdots | g_n] = g_1[g_2 | \cdots | g_n] + \sum_{i=1}^{n-1} (-1)^i [g_1 | \cdots | g_ig_{i+1} | \cdots | g_n] + (-1)^n [g_1 | \cdots | g_{n-1}] . $$ {#eq:grco-bar}
:::

::: proof
$dd(g_0, \dots, g_n)$'de, $i < j$ elemanlarını içermeyen demet iki kez görünür. Önce $g_i$ giderse işareti $(-1)^i(-1)^{j-1}$'dir. Önce $g_j$ giderse $(-1)^j(-1)^i$'dir. Demek ki $dd = 0$'dır. Ayrıca $\varepsilon d(g_0, g_1) = 1 - 1 = 0$'dır.

Değişmeli grupların homomorfizmalarını, $\mathbb{Z}$ üzerinde $h(1) = (1)$ ve $F_n$ üzerinde $h(g_0, \dots, g_n) = (1, g_0, \dots, g_n)$ ile tanımlayın. $dh(g_0, \dots, g_n)$'de $i = 0$ terimi $(g_0, \dots, g_n)$'dir, ötekiler ise $-hd(g_0, \dots, g_n)$'dir; burada $n = 0$ için $d$'nin yerini $\varepsilon$ alır. Demek ki $dh + hd = 1$'dir ve kompleks, değişmeli grupların bir kompleksi olarak büzülebilirdir. Demek ki tamdır.

$G$ grubu $F_n$'nin $G^{n+1}$ tabanını permüte eder ve her yörüngede, ilk elemanı $1$ olan yalnız bir demet vardır. Böyle her demet, yalnız bir $(g_1, \dots, g_n)$ için $[g_1 | \cdots | g_n]$'dir. Demek ki bu elemanlar $\mathbb{Z}[G]$ üzerinde bir tabandır. $[g_1 | \cdots | g_n]$'nin $1$ elemanını atarsak $(g_1, g_1g_2, \dots) = g_1(1, g_2, g_2g_3, \dots)$ elde ederiz. $0 < i < n$ olmak üzere $g_1 \cdots g_i$ elemanını atarsak, onun sol komşusundan sağ komşusuna adım $g_ig_{i+1}$'dir. Son eleman $g_n$'yi de götürür.
:::

::: lean thm:grco-bar
:::

Bu, **bar çözülümü**dür (bar resolution); adı, gösterimdeki çubuklardan (bar) gelir. $G$-modüllerinin bir $F_n \to A$ homomorfizması tabandaki değerleriyle verilir. Demek ki $\operatorname{Hom}_G(F_n, A)$, bütün $f\colon G^n \to A$ fonksiyonlarının, yani *kozincirlerin* $C^n(G, A)$ grubudur ve $H^n(G, A)$, şu diferansiyelli kompleksin kohomolojisidir:
$$ (df)(g_1, \dots, g_{n+1}) = g_1f(g_2, \dots, g_{n+1}) + \sum_{i=1}^{n} (-1)^i f(\dots, g_ig_{i+1}, \dots) + (-1)^{n+1} f(g_1, \dots, g_n) . $$ {#eq:grco-cochain}
Bir kozincir, değişkenlerinden biri $1$ olur olmaz $0$ oluyorsa *normalleştirilmiştir*. Normalleştirilmiş kozincirler bir alt kompleks oluşturur ve onun kohomolojisi aynıdır (@exr:grco-normalized).

::: algorithm alg:grco-cochains (Küçük bir grubun kohomolojisi)
Girdi: sonlu bir $G$ grubunun çarpım tablosu, $A = \mathbb{Z}^r$ ya da $A = \mathbb{F}_p^r$ üzerindeki etkisinin matrisleri ve bir $n$ derecesi. Çıktı: $i \leq n$ için $H^i(G, A)$.

1. $i \leq n + 1$ için, $G$'nin $1$'den farklı $i$ elemanının demetlerini listeleyin. Bunlar $i$ dereceli normalleştirilmiş kozincirleri indisler.
2. Her derecede $d$'nin matrisini @eq:grco-cochain ile yazın. Bir değişkeni $1$ olan her terimi atın.
3. Kompleksin kohomolojisini alın: $\mathbb{Z}$ üzerinde @alg:chcx-cohomology algoritmasındaki gibi Smith normal biçimiyle, $\mathbb{F}_p$ üzerinde ranklarla.
:::

2\. adım, $n + 1$ elemanlı bir `x` demeti için, programın şu parçasıdır. `add` fonksiyonu, bir bloğun bir katını `x`'in satırına, daha kısa bir demetin sütunlarında ekler ve bir eleman $1$ ise hiçbir şey yapmaz. `g` tablosunda çarpımlar, `m.Act`'te etkinin matrisleri vardır.

```go file=examples/A10/grco/grco.go region=differential
add(row, x[1:], 1, m.Act[x[0]])
sign := int64(1)
for i := range n {
    sign = -sign
    y := append([]int(nil), x[:i]...)
    y = append(y, g[x[i]][x[i+1]])
    add(row, append(y, x[i+2:]...), sign, id)
}
add(row, x[:n], -sign, id)
```

Matrislerin $(\lvert G \rvert - 1)^i r$ satırı vardır, dolayısıyla bu, küçük gruplar ve küçük dereceler için bir araçtır. Sıradaki kısımda daha iyi çözülümler vardır.

## Düşük dereceler

İlk üç diferansiyel şunlardır:
$$ (da)(g) = ga - a , \qquad (df)(g, h) = gf(h) - f(gh) + f(g) , $$
$$ (df)(g, h, k) = gf(h, k) - f(gh, k) + f(g, hk) - f(g, h) . $$ {#eq:grco-low}
$1$ dereceli bir koçevrim, şu eşitliği sağlayan bir $f\colon G \to A$ fonksiyonudur:
$$ f(gh) = f(g) + gf(h) . $$ {#eq:grco-crossed}
Böyle bir fonksiyona **çaprazlanmış homomorfizma** (crossed homomorphism) denir. $g \mapsto ga - a$ kosınırları *esas* çaprazlanmış homomorfizmalardır. $G$'nin $A$ üzerindeki etkisi aşikârsa çaprazlanmış bir homomorfizma bir homomorfizmadır, esas olanlar $0$'dır ve $H^1(G, A) = \operatorname{Hom}(G, A)$'dır.

::: lemma lem:grco-crossed (Çaprazlanmış homomorfizmalar ve genişletme ideali) {lean="none: the proof is long and is left to a later pass"}
$f(g) = \varphi(g - 1)$ formülü, $G$-modüllerinin $\varphi\colon I_G \to A$ homomorfizmaları ile $f\colon G \to A$ çaprazlanmış homomorfizmaları arasında birebir örten bir eşleme verir.
:::

::: proof
$g \neq 1$ olan $g - 1$ elemanları $I_G$ değişmeli grubunun bir tabanıdır ve çaprazlanmış bir homomorfizma için $f(1) = f(1) + f(1)$'dir, dolayısıyla $f(1) = 0$'dır. Demek ki $f(1) = 0$ olan $f$ fonksiyonları $\varphi$ toplamsal dönüşümlerine karşılık gelir. $h(g - 1) = (hg - 1) - (h - 1)$'dir. Demek ki $\varphi(h(g-1)) = h\varphi(g-1)$ eşitliği $f(hg) - f(h) = hf(g)$ olduğunu söyler.
:::

Birinci homoloji grubu A3'ten bilinir. $[G, G]$ komütatör alt grubu, $G^{\mathrm{ab}} = G/[G, G]$ de en büyük değişmeli bölüm grubu olsun.

::: proposition prop:grco-h1-homology (Birinci homoloji grubu)
$H_1(G, \mathbb{Z}) \cong I_G/I_G^2 \cong G^{\mathrm{ab}}$'dir; burada $g - 1$, $g$'nin sınıfına karşılık gelir.
:::

::: proof
$0 \to I_G \to \mathbb{Z}[G] \to \mathbb{Z} \to 0$ dizisi şu tam diziyi verir:
$$ H_1(G, \mathbb{Z}[G]) \to H_1(G, \mathbb{Z}) \to (I_G)_G \to \mathbb{Z}[G]_G \to \mathbb{Z} \to 0 . $$
Birinci grup $0$'dır, çünkü $\mathbb{Z}[G]$ projektiftir. $\mathbb{Z}[G]_G = \mathbb{Z}[G]/I_G$ modülü $\mathbb{Z}$'dir, dolayısıyla son dönüşüm bir izomorfizmadır. Demek ki $H_1(G, \mathbb{Z}) \cong (I_G)_G = I_G/I_G^2$'dir.

$I_G/I_G^2$'de $gh - 1 = (g-1)(h-1) + (g-1) + (h-1) \equiv (g - 1) + (h - 1)$'dir. Demek ki $g \mapsto g - 1$, $G$'den değişmeli bir gruba bir homomorfizmadır ve $G^{\mathrm{ab}}$ üzerinden çarpanlara ayrılır. Tersine, $\psi\colon I_G \to G^{\mathrm{ab}}$, $g - 1$'i $g$'nin sınıfına gönderen toplamsal dönüşüm olsun. $I_G^2$ grubunu $(g-1)(h-1) = (gh - 1) - (g-1) - (h-1)$ çarpımları üretir ve $\psi$ onları $0$'a gönderir. İki dönüşüm birbirinin tersidir.
:::

::: lean prop:grco-h1-homology
:::

::: check chk:grco-definition
1. $G$ sonlu olsun. $\mathbb{Z}[G]^G$ ve $\mathbb{Z}[G]_G$'yi bulun. $G$ sonsuz olduğunda ne değişir?
2. $f$ çaprazlanmış bir homomorfizma olsun. $f(g^{-1})$ ve $f(g^2)$'yi $f(g)$ ile ifade edin.
3. $2$ dereceli hangi kozincir, $1$ dereceli sabit $c$ kozincirinin $d$'sidir?
:::
