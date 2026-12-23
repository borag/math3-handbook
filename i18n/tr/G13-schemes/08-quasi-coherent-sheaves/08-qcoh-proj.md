---
title: "Projektif uzay üzerinde demetler"
source: content/G13-schemes/08-quasi-coherent-sheaves/08-qcoh-proj.md
source_hash: "80da7728"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir dereceli modülün demeti

$\operatorname{Spec} A$ üzerinde bir modül bir demet verir. Projektif uzay üzerinde bunu bir dereceli modül yapar. $A$ herhangi bir halka, $n \ge 0$ ve, dereceye göre derecelendirmeyle, $S = A[x_0, \dots, x_n]$ olsun. $\mathbb{P} = \mathbb{P}^n_A$ yazarız. @def:schm-projective-space gereğince bu, $U_i = \operatorname{Spec} A_i$ afin şemalarından yapıştırılmıştır; burada $A_i = A[x_0/x_i, \dots, x_n/x_i]$, $S_{x_i}$'deki derecesi $0$ olan elemanların halkasıdır.

A7'de bir dereceli modülün dereceleri $n \ge 0$'dır (@def:hsam-graded-module). Burada negatif derecelere izin veririz. Bir *dereceli $S$-modülü*, $S_e M_d \subseteq M_{d + e}$ olacak biçimde alt gruplara bir $M = \bigoplus_{d \in \mathbb{Z}} M_d$ ayrışması olan bir $S$-modülüdür. A7'nin modülleri, $d < 0$ için $M_d = 0$ olanlardır. $e \in \mathbb{Z}$ için $M(e)$ *kaydırılmış modülü*, $M(e)_d = M_{d + e}$ yeni dereceleriyle $M$'dir.

Derecesi $e \geq 1$ olan bir $f \in S$ homojen elemanı için $M_f$ modülü $S_f$ üzerinde derecelidir: $m \in M_d$ olan $m/f^r$ kesrinin derecesi $d - re$'dir. Derecesi $0$ olan parçası için $M_{(f)}$ yazarız. Demek ki $S_{(x_i)} = A_i$'dir ve $M_{(x_i)}$, $A_i$ üzerinde bir modüldür.

::: lemma lem:qcoh-graded-pieces (Ortak kısım) {lean="none: the proof is long and is left to a later pass"}
$M$ bir dereceli $S$-modülü olsun. $M_{(x_ix_j)}$ modülü, $M_{(x_i)}$ $A_i$-modülünün, $A_i$'nin $x_j/x_i$ elemanında yerelleştirmesidir.
:::

::: proof
$S_{x_i}$'de $x_j$ ve $x_j/x_i$ elemanları bir tersinir eleman çarpanıyla ayrılır. Demek ki $M_{x_ix_j}$, $M_{x_i}$'nin $x_j/x_i$'deki yerelleştirmesidir. Bu elemanın derecesi $0$'dır. Demek ki yerelleştirme her derecede yapılabilir ve $0$ derecesinde bu, iddiadır.
:::

$U_i \cap U_j$ ortak kısmı, yani $U_i$'nin $D(x_j/x_i)$ açık kümesi üzerinde, $M_{(x_i)}$'nin demeti $M_{(x_ix_j)}$'nin demetidir. $M_{(x_j)}$'nin demeti aynı demete kısıtlanır. Demek ki $U_i$'ler üzerindeki demetler, yapıştırma dönüşümleri $M_{(x_ix_j)}$'nin birim dönüşümü olmak üzere yapışır. $U_i \cap U_j \cap U_l$ üzerindeki koçevrim koşulu geçerlidir, çünkü oradaki bütün dönüşümler $M_{(x_ix_jx_l)}$'nin birim dönüşümüdür. @thm:lrs-glue-sheaves gereğince tek bir demet elde ederiz.

::: definition def:qcoh-graded (Bir dereceli modülün demeti) {lean="none: the definition is left to a later pass, with the results that use it"}
Bir $M$ *dereceli modülünün demeti*, $\Gamma(U_i, \widetilde{M}) = M_{(x_i)}$ ve yukarıdaki yapıştırmayla, $\mathbb{P}^n_A$ üzerindeki $\widetilde{M}$ kuazi koherent demetidir. $\mathcal{O}(1) = \widetilde{S(1)}$ demeti **burgu demeti**dir (twisting sheaf) ve her $d \in \mathbb{Z}$ için $\mathcal{O}(d) = \widetilde{S(d)}$ koyarız. Bir $\mathcal{F}$ $\mathcal{O}_{\mathbb{P}}$-modülü için $\mathcal{F}(d) = \mathcal{F} \otimes \mathcal{O}(d)$ yazarız.
:::

$M \mapsto \widetilde{M}$ funktörü tamdır, çünkü her $U_i$ üzerinde bir yerelleştirme ve derecesi $0$ olan parçadır. Direkt toplamlarla değişmelidir.

$U_i$ üzerinde $\mathcal{O}(d)$ nedir? $S_{x_i}$'de derecesi $d$ olan bir eleman, $x_i^d$ ile derecesi $0$ olan bir elemanın çarpımıdır. Demek ki
$$ \Gamma(U_i, \mathcal{O}(d)) = x_i^d A_i , $$ {#eq:qcoh-twist-basis}
ve $\mathcal{O}(d)$, $U_i$ üzerinde $x_i^d$ tabanıyla, rankı $1$ olan yerel serbest demettir.

Bir kesit $U_i$ üzerinde $s_i x_i^d$, $U_j$ üzerinde ise $s_j x_j^d$ ise $s_i = (x_j/x_i)^d s_j$'dir. Bir cisim üzerinde bunlar G7'nin $\mathcal{O}(d)$ doğru demetinin geçiş fonksiyonlarıdır (@def:vspc-twist, @eq:vspc-section).

::: proposition prop:qcoh-twist (Burgular) {lean="none: the statement uses the sheaf on Proj of a graded module, which this library has not stated yet"}
Bir $M$ dereceli $S$-modülü ve $d \in \mathbb{Z}$ için $\widetilde{M} \otimes \mathcal{O}(d) \cong \widetilde{M(d)}$'dir. Özel olarak $\mathcal{O}(d) \otimes \mathcal{O}(e) \cong \mathcal{O}(d + e)$'dir ve her $\mathcal{F}$ $\mathcal{O}_{\mathbb{P}}$-modülü için $\mathcal{F}(d)(e) \cong \mathcal{F}(d + e)$'dir.
:::

::: proof
$U_i$ üzerinde $M_{(x_i)} \otimes_{A_i} x_i^d A_i \to M(d)_{(x_i)}$, $m \otimes x_i^d \mapsto x_i^d m$ dönüşümü bir izomorfizmadır, çünkü $x_i$, $S_{x_i}$'de tersinirdir. Bu, $M_{x_i}$'de çarpmadır, dolayısıyla bu dönüşümler ortak kısımlar üzerinde uyuşur. İkinci iddia, $d$ yerine $e$ ile, $M = S(d)$ durumudur. Üçüncü iddia ikinciden çıkar.
:::

## Kesitler formlardır

::: theorem thm:qcoh-sections ($\mathcal{O}(d)$'nin kesitleri) {lean="none: the statement uses the twisting sheaves on Proj, which this library has not stated yet"}
$A$ bir halka, $n \ge 1$ ve $d \in \mathbb{Z}$ olsun. Bir $F$ formunu, her $U_i$ üzerinde değeri $F \in x_i^d A_i$ olan kesite gönderen
$$ S_d \to \Gamma(\mathbb{P}^n_A, \mathcal{O}(d)) , $$ {#eq:qcoh-sections}
dönüşümü, $A$-modüllerinin bir izomorfizmasıdır. $d < 0$ için iki taraf da $0$'dır.
:::

::: proof
$L = S_{x_0 \cdots x_n} = A[x_0^{\pm 1}, \dots, x_n^{\pm 1}]$ olsun. $a \in \mathbb{Z}^{n + 1}$ olan bütün $x^a = x_0^{a_0} \cdots x_n^{a_n}$ tek terimlileri onun $A$-tabanıdır. Bütün $x_i^dA_i$ modülleri ve ortak kısımlar üzerindeki bütün kesitler $L$'nin alt modülleridir ve kısıtlama kapsamadır. Demek ki $\mathbb{P}^n_A$ üzerinde bir kesit, her $x_i^d A_i$'de bulunan tek bir $s \in L$ elemanıdır.

$x_i^d A_i$ modülünü, $a_0 + \dots + a_n = d$ ve bütün $j \ne i$'ler için $a_j \ge 0$ olan $x^a$ tek terimlileri gerer. $n \ge 1$ olduğundan iki farklı $i$ indisi vardır. Bunlar birlikte bütün $j$'ler için $a_j \ge 0$ verir. Demek ki kesişimi $S$'deki $d$ dereceli tek terimliler gerer, yani kesişim $S_d$'dir.
:::

$n = 0$ durumu farklıdır. O zaman yalnız bir parça ve yalnız bir koşul vardır ve $x_0$'ın negatif bir üssünü yasaklayan ikinci bir indis yoktur. Demek ki her $d \in \mathbb{Z}$ için, negatif $d$ için de, $\Gamma(\mathbb{P}^0_A, \mathcal{O}(d)) = A x_0^d$'dir. Teorem orada $A \ne 0$ ve $d < 0$ için geçersizdir.

Bir cisim üzerinde teorem @prop:vspc-sections önermesidir ve şimdi $\mathbb{Z}$ üzerinde ve her halka üzerinde geçerlidir. $d = 0$ için @prop:schm-projective-functions önermesidir.

::: example ex:qcoh-quadrics (Derecesi 2 olan formlar)
$\mathbb{P}^2_A$ üzerinde $\mathcal{O}(2)$'nin kesitleri, tabanı $x_0^2$, $x_0x_1$, $x_0x_2$, $x_1^2$, $x_1x_2$, $x_2^2$ olan bir serbest $A$-modülüdür. Rank $6$'dır. Genelde $d \ge 0$ için $S_d$, rankı $\binom{n + d}{n}$ olan serbest modüldür. @fig:qcoh-twist, $\mathbb{P}^1$ üzerindeki tabanları gösterir.
:::

::: figure fig:qcoh-twist {fig=g13-qcoh-twist width=0.95}
$d$, $-2$'den $3$'e giderken $\mathbb{P}^1$ üzerinde $\mathcal{O}(d)$'nin kesitleri. $d$'nin satırında $a$ sütunu $x_0^{d - a}x_1^a$ tek terimlisini temsil eder. $U_0$ üzerinde $x_1$'in üssü en az $0$ olmalıdır: birinci doğrunun sağındaki işaretler. $U_1$ üzerinde $x_0$'ın üssü en az $0$ olmalıdır: ikinci doğrunun solundaki işaretler. Dolu işaretler iki koşulu da sağlar, soluk işaret ise hiçbirini sağlamaz.
:::

::: example ex:qcoh-minus-one (Kesit yok, ama bir burgudan sonra yeterince var)
$A \ne 0$ olsun. $\mathbb{P}^1_A$ üzerinde $\mathcal{O}(-1)$ demetinin yalnızca $0$ kesiti vardır. Demet $0$ değildir, çünkü her parça üzerinde rankı $1$ olan serbest demettir. Demek ki global kesitler onu görmez. Ama $\mathcal{O}(-1) \otimes \mathcal{O}(1) = \mathcal{O}$'nun, onu üreten $1$ kesiti vardır. Bu, $U \mapsto \mathcal{F}(U) \otimes \mathcal{G}(U)$ ön demetinin bir demet olmak zorunda olmadığını da gösterir: $U = \mathbb{P}^1_A$'da $\mathcal{O}(-1)$ ve $\mathcal{O}(1)$ için değeri $0$'dır.
:::

## Bir demetten bir dereceli modüle

Global kesitlerin tek bir modülü bir demeti bilmek için yetmez. Bütün burgular birlikte yeter. Bir $\mathcal{F}$ $\mathcal{O}_{\mathbb{P}}$-modülü için şunu koyalım:
$$ \Gamma_\ast(\mathcal{F}) = \bigoplus_{d \in \mathbb{Z}} \Gamma(\mathbb{P}^n_A, \mathcal{F}(d)) . $$ {#eq:qcoh-gamma-star}
Bir $F \in S_e$ formu $\mathcal{O}(e)$'nin bir kesitidir ve $s \mapsto s \otimes F$, $\Gamma(\mathbb{P}, \mathcal{F}(d))$'yi $\Gamma(\mathbb{P}, \mathcal{F}(d + e))$'ye gönderir. Demek ki $\Gamma_\ast(\mathcal{F})$ bir dereceli $S$-modülüdür. @thm:qcoh-sections gereğince $n \ge 1$ için $\Gamma_\ast(\mathcal{O}) = S$'dir.

::: theorem thm:qcoh-gamma-star (Her kuazi koherent demet derecelidir) {lean="none: the statement uses the sheaf on Proj of a graded module, which this library has not stated yet"}
$\mathcal{F}$, herhangi bir $A$ halkası ve $n \ge 0$ için $\mathbb{P}^n_A$ üzerinde bir kuazi koherent demet olsun. $\Gamma_\ast(\mathcal{F})$ dereceli modülünün demeti $\mathcal{F}$'ye izomorftur.
:::

::: proof
$M = \Gamma_\ast(\mathcal{F})$ olsun. $U_i$ üzerinde $x_i$ kesiti $\mathcal{O}(1)$'i üretir. Demek ki $s \in \Gamma(\mathbb{P}, \mathcal{F}(d))$ için $s|_{U_i} = t \otimes x_i^d$ olan tam olarak bir $t \in \Gamma(U_i, \mathcal{F})$ vardır. $s/x_i^d \in M_{(x_i)}$'yi $t$'ye göndeririz. Bu iyi tanımlıdır, çünkü $s \otimes x_i$ ve $x_i^{d + 1}$ aynı $t$'yi verir. Dönüşümler doğrusaldır ve ortak kısımlar üzerinde uyuşurlar. Demek ki bir $\widetilde{M} \to \mathcal{F}$ morfizmamız vardır.

$\mathcal{L} = \mathcal{O}(1)$ ve $f = x_i$'ye uygulanan @lem:qcoh-extend gereğince $U_i$ üzerinde birebir örtendir. Burada $\mathbb{P}_{x_i} = U_i$'dir ve $\mathbb{P}$ kuazi kompakt ve kuazi ayrılmıştır. *Birebir*: $t = 0$ ise $s|_{U_i} = 0$'dır, dolayısıyla bir $r$ için $s \otimes x_i^r = 0$ ve $s/x_i^d = 0$'dır. *Örten*: her $t$ için bir $t \otimes x_i^r$, $s \in \Gamma(\mathbb{P}, \mathcal{F}(r))$'ye genişler ve $s/x_i^r$, $t$'ye gider.
:::

$n \ge 1$ olmak üzere $\mathbb{P}^n_A$'nın bir $Z$ kapalı alt şeması için $I = \Gamma_\ast(\mathcal{I}_Z)$ modülü $S$'nin bir idealidir: $Z$ üzerinde sıfır olan formların toplamlarından oluşur. Teorem $\widetilde{I} = \mathcal{I}_Z$ verir. Demek ki $\mathbb{P}^n_A$'nın her kapalı alt şeması homojen denklemlerle verilir. Farklı homojen idealler aynı alt şemayı verebilir (@exr:qcoh-large-degrees).

::: check chk:qcoh-proj
1. $\mathbb{P}^3_{\mathbb{Z}}$ üzerinde $\mathcal{O}(2)$'nin kesitlerini, bunların rankını ve $x_0x_1$'in $U_0$'a kısıtlamasını tabanın bir katı olarak bulun.
2. $\mathbb{P}^1_k$ üzerinde $M = S/(x_0)$ olsun. $M_{(x_0)}$ ve $M_{(x_1)}$'i hesaplayın. $\widetilde{M}$ hangi demettir?
3. $\mathbb{P}^1_k$'nin $Z = V(x_1)$ noktası için $\mathcal{I}_Z \cong \mathcal{O}(-1)$'dir. @eq:qcoh-ideal-sequence dizisinin $\mathcal{O}(-1)$ ile tensör çarpımını alın ve global kesitler üzerindeki dönüşümün örten olmadığını gösterin.
4. $\mathbb{P}^1_k$'nin $(1 : 0)$ noktasının yapı demetini veren ve bütün negatif derecelerde $0$ olan bir dereceli modül bulun. Bunun $\Gamma_\ast$'ı hangisidir?
:::
