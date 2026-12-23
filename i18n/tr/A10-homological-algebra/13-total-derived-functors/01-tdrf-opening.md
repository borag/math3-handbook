---
title: "Türetilmiş kategorisi aynı olan iki cebir"
source: content/A10-homological-algebra/13-total-derived-functors/01-tdrf-opening.md
source_hash: "2b5de537"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir sırada üç köşe

$k$ bir cisim olsun. $R$, $k$ üzerindeki $3 \times 3$ üst üçgen matrislerin halkası olsun; matris birimleri, $i \leq j$ için $e_{ij}$'dir. Bir $M$ sol $R$-modülü, $M_i = e_{ii}M$ uzaylarının direkt toplamıdır ve $e_{12}$ ile $e_{23}$ şu doğrusal dönüşümler olarak etki eder:
$$ M_3 \to M_2 \to M_1 . $$ {#eq:tdrf-row}
Demek ki $R$, iki oktan oluşan bir sıranın yol cebiridir ve modülleri bu sadağın temsilleridir (@prop:lmod-quiver-modules).

$e_{13}r$ ve $re_{13}$ çarpımları $e_{13}$'ün katlarıdır. Dolayısıyla $ke_{13}$ bir idealdir ve
$$ S = R/ke_{13} $$ {#eq:tdrf-relation}
boyutu $5$ olan bir cebirdir. $e_{13} = e_{12}e_{23}$ olduğundan bir sol $S$-modül, bileşkesi $0$ olan bir @eq:tdrf-row sırasıdır.

::: example ex:tdrf-opening (Modüller ve global boyut)
$1 \leq i \leq j \leq 3$ için $[i, j]$, $i, \dots, j$ köşelerinde $k$, öteki yerlerde $0$ olan ve $k$ uzayları arasındaki dönüşümleri $1$ olan $R$-modülü olsun. Bu altı modül, sonlu boyutlu ayrışmaz $R$-modülleridir. $P_j = Re_{jj}$ projektif modülü $[1, j]$'dir, dolayısıyla $P_1 \subset P_2 \subset P_3$ ve $P_0 = 0$ ile $[i, j] = P_j/P_{i-1}$'dir.

Her $M$ $R$-modülü için
$$ 0 \to P_1 \otimes_k M_2 \oplus P_2 \otimes_k M_3 \to \bigoplus_{i=1}^{3} P_i \otimes_k M_i \to M \to 0 , \qquad x \otimes m \mapsto xe_{i,i+1} \otimes m - x \otimes e_{i,i+1}m , $$ {#eq:tdrf-standard}
dizisi tamdır; burada birinci terimde $x \in P_i$ ve $m \in M_{i+1}$'dir. Dolayısıyla $\operatorname{gl.dim} R = 1$'dir. $[2, 2] = P_2/P_1$ modülü projektif değildir.

$S$ üzerinde $[1, 3]$ dışında bu modüllerin hepsi kalır. Projektif modüller $S_1 = [1, 1]$, $[1, 2]$ ve $[2, 3]$'tür. $S_3 = [3, 3]$ basit modülünün minimal çözülümü şudur:
$$ 0 \to [1, 1] \to [1, 2] \to [2, 3] \to S_3 \to 0 . $$ {#eq:tdrf-relation-resolution}
Dolayısıyla $\operatorname{Ext}^2_S(S_3, S_1) = k$'dir. Öteki iki basit modülün projektif boyutları $0$ ve $1$'dir. Her modülün, katmanları yarı basit olan sonlu bir filtrasyonu vardır, dolayısıyla $\operatorname{gl.dim} S = 2$'dir.
:::

@prop:exto-morita gereğince $R$-modülleri ile $S$-modülleri arasında hiçbir denklik yoktur. Türetilmiş kategorilerin bir denkliği bazı modülleri komplekslere göndermek zorundadır.

## Bir funktörün yapması gereken

Toplamsal bir $F\colon \mathcal{A} \to \mathcal{B}$ funktörü kompleksler ve homotopi sınıfları üzerinde etki eder. Türetilmiş kategoriler üzerinde düzeltmesiz olarak ancak asiklik kompleksleri koruyorsa, yani ancak iki yandan tam ise etki eder. En iyi vekili arıyoruz. İyi özellikleri olan bir $T$ modülü için bunu $F = \operatorname{Hom}_R(T, -)$'ye uygularız. Değerler, $T$'nin endomorfizma halkası üzerindeki modüllerdir. Birden çok kohomoloji grubu olan $\mathbf{R}F(A)$ kompleksleri tam da Abel kategorilerinde eksik olan şeydir.

Açılış sorusunun yanıtı Kısım 13.7'dedir. Orada $T$, altı modülden üçünün bir toplamıdır, endomorfizma halkası, çarpımların sırası ters çevrilmiş olarak $S$'dir ve $\mathbf{R}F$ bir $\mathsf{D}(R) \to \mathsf{D}(S)$ denkliğidir.

::: check chk:tdrf-opening
1. $[i, j] = [1, 2]$ ve bütün $[i', j']$ için $\dim \operatorname{Hom}_R([i, j], [i', j'])$'yü bulun.
2. $\operatorname{Hom}_R(P_j, -)$ iki yandan tam mıdır? $\operatorname{Hom}_R(P_j, M)$ nedir?
3. @eq:tdrf-standard içindeki boyutların $1$ köşesinde uyuştuğunu kontrol edin.
:::
