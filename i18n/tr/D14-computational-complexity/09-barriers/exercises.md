---
title: Alıştırmalar
source: content/D14-computational-complexity/09-barriers/exercises.md
source_hash: "50424cb3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:barr-nl-conl {level=1}
Her $A$ kümesi için, @def:barr-relativizing içindeki makinelerle, $\mathrm{NL}^A = \mathrm{coNL}^A$ olduğunu gösterin. @thm:spcx-immerman-szelepcsenyi ispatının hangi satırı kâhini kullanır ve soru şeridinin alana sayılmasını neden kullanır?
:::

::: exercise exr:barr-p-poly {level=1}
Her $A$ kümesi için $\mathrm{P}^A \subseteq \mathrm{P/poly}^A$ olduğunu gösterin; burada $\mathrm{P/poly}^A$'nın devrelerinin, @def:barr-relativizing içindeki gibi, $A$ için kapıları vardır. Soru kelimesinin uzunluğu zaman sınırına kadar herhangi bir sayı olabilir. Devre bununla nasıl başa çıkar?
:::

::: exercise exr:barr-count-tables {level=1}
(a) $n$ değişkenli kaç doğruluk tablosu vardır? (b) İki değişkenli kaç fonksiyon her iki değişkene de bağlıdır? (c) Bir özellik $c = 1$ sabitiyle büyüktür. $n = 10$ yeterince büyükse $10$ değişkenli en az kaç fonksiyon içerir?
:::

::: exercise exr:barr-and {level=1}
$f(x_1, x_2) = x_1 \wedge x_2$ olsun. (a) $\mathbb{F}_5$ üzerindeki çok doğrusal genişletmesini ve $(3, 3)$'teki değerini bulun. (b) Her değişkene göre derecesi en çok $2$ olan ikinci bir genişletme verin ve onun $(3, 3)$'teki değerini hesaplayın.
:::

::: exercise exr:barr-bpp {level=2}
İki adımda $\mathrm{P}^A = \mathrm{BPP}^A \neq \mathrm{NP}^A$ olan bir $A$ kümesi bulun. (a) Rastgele bir $A$ kâhini için $1$ olasılıkla $\mathrm{BPP}^A \subseteq \mathrm{P}^A$ olduğunu gösterin: makinenin rastgele seçimlerini, $A$'nın, makinenin soramayacağı kadar uzun kelimelere verdiği cevaplardan alın. (b) (a)'yı @thm:barr-random-oracle ile birleştirin.
:::

::: exercise exr:barr-np-pspace {level=2}
$A = \mathrm{TQBF}$ olsun. (a) $\mathrm{NP}^A = \mathrm{PSPACE}^A$ olduğunu her adımıyla gösterin. (b) $\mathrm{NP}^A = \mathrm{coNP}^A$ olduğunu ve bütün $k$'ler için $\Sigma_k^{p, A} = \mathrm{P}^A$ olduğunu gösterin. (c) (a), soru şeridinin hücrelerinin alana sayılmasını nerede kullanır?
:::

::: exercise exr:barr-zero-one {level=2}
@thm:barr-random-oracle kullanmadan, rastgele bir $A$ kâhini için $\mathrm{P}^A = \mathrm{NP}^A$ olayının olasılığının $0$ ya da $1$ olduğunu gösterin. (İpucu: $A$'yı sonlu sayıda kelimede değiştirin ve @thm:indep-kolmogorov-01 kullanın.) Aynı argüman $\mathrm{NP}^A = \mathrm{coNP}^A$ için de işler mi?
:::

::: exercise exr:barr-mcsp-np {level=2}
(a) $\mathrm{MCSP} \in \mathrm{NP}$ ispatını ayrıntılı olarak yazın: bir devrenin kodu, sertifikanın uzunluğu ve denetlemenin zamanı. (b) İkinci bir problemde girdi, $n$ girdili bir $C$ devresi ve bir $s$ sayısıdır. Soru, en çok $s$ kapılı bir devrenin $C$ ile aynı fonksiyonu hesaplayıp hesaplamadığıdır. Bu problemin $\Sigma_2^p$ içinde olduğunu gösterin.
:::

::: exercise exr:barr-not-useful {level=2}
Aşağıdaki özelliklerin her birinin yapıcı ve büyük olduğunu gösterin ve içinde küçük devreli bir fonksiyon bulun. (a) $f(0^n) = 0$. (b) $f$'nin $1$ değerini aldığı kelimelerin sayısı tek sayıdır. Büyüklük olarak tümel evetlemelerin sayısı alınırsa (b), tümel evetlemelerin tikel evetlemelerine karşı yararlı mıdır?
:::

::: exercise exr:barr-not-large {level=2}
(a) $\mathcal{P}_n$, $n$ değişkenin paritesini ve onun değillemesini içersin. $\mathcal{P}$'nin yapıcı ve her sabit $d$ derinliğindeki devrelere karşı yararlı olduğunu, ama büyük olmadığını gösterin. (b) $d \geq 2$ ve $S$ sabit olsun ve $n$ değişkenin paritesinin, derinliği $d + 3$ olan ve en çok $2S + 5$ kapılı hiçbir devresi olmadığını varsayalım. $n$ değişkenli bütün fonksiyonların en az yarısının, derinliği $d$ olan ve en çok $S$ kapılı hiçbir devresi olmadığını gösterin. Bu neden bir doğal ispat vermez?
:::

::: exercise exr:barr-unique {level=2}
(a) Bir cisim üzerinde, $\{0, 1\}^n$'nin bütün kelimelerinde $0$ olan çok doğrusal bir polinomun sıfır polinomu olduğunu $n$ üzerinde tümevarımla ispatlayın. (b) $p$ bir asal olsun. $\mathbb{F}_p$ üzerinde, her değişkene göre derecesi en çok $2$ olan $n$ değişkenli kaç polinom, $\{0, 1\}^n$ üzerinde verilen bir fonksiyonu genişletir?
:::

::: exercise exr:barr-up {level=2}
$A$ kâhinli nondeterministik bir makine bir kümeye polinom zamanda karar veriyorsa ve her girdide en çok bir kabul eden yolu varsa küme $\mathrm{UP}^A$ içindedir. (a) @thm:phie-baker-gill-solovay teoreminin $B$ kümesi için $\mathrm{P}^B \neq \mathrm{UP}^B$ olduğunu gösterin. (b) @sec:barr-random-oracle kısmındaki $L_A$ için makine bir tanık tahmin eder. Rastgele bir kâhin için, makinenin $1^{10}$ üzerinde en çok bir kabul eden yolu olması olasılığını hesaplayın. (c) Makinenin bütün girdilerde en çok bir kabul eden yolu olması olasılığının $0$ olduğunu gösterin.
:::

::: exercise exr:barr-fix-polynomial {level=2}
$K$ en az $3$ elemanlı bir cisim olsun ve $V$, $K$ üzerinde, her değişkene göre derecesi en çok $2$ olan $n$ değişkenli polinomların uzayı olsun. (a) Bir $c \in K \setminus \{0, 1\}$ için, $\{0, 1, c\}^n$'nin $3^n$ noktasındaki değerlerin $V$'nin her polinomunu belirlediğini gösterin. (b) $3^n$'den az noktadan oluşan hiçbir kümenin bunu yapmadığını gösterin. (c) Bir makine, polinomun kelimeler üzerinde bilinen bir fonksiyonu genişlettiğini biliyor. Onu kaç nokta daha belirler ve bu sayı neden aynı zamanda gereklidir?
:::

::: exercise exr:barr-parity-natural {level=3}
Håstad'ın yönteminin şu sonucunu verilmiş kabul edin. Bütün $d$ ve $k$ için şu özelliği taşıyan $\delta > 0$ ve $n_0$ vardır. $n \geq n_0$ olsun ve en çok $n^k$ kapılı, $n$ girdili ve derinliği $d$ olan bir devre alın. O zaman girdilerinden bazılarının değerleri, devre sabit olacak ve en az $n^\delta$ girdi serbest kalacak şekilde sabitlenebilir. $r(n) = \lceil 2 \log_2 n \rceil + 1$ olsun ve $\mathcal{R}_n$, boyutu $r(n)$ olan hiçbir alt küpte sabit olmayan fonksiyonları içersin. $\mathcal{R}$'nin doğal ve her sabit derinlikteki ve polinom büyüklükteki devrelere karşı yararlı olduğunu ve paritenin bu özelliği taşıdığını gösterin.
:::

::: exercise exr:barr-factoring {level=3}
C9'un üreteçlerini Goldreich, Goldwasser ve Micali'nin kuruluşuyla birleştiren şu olguyu verilmiş kabul edin. Bir $\delta > 0$ ve bütün büyük $n$'ler için, büyüklüğü $2^{n^\delta}$ olan hiçbir devrenin, her biri $\lceil n/2 \rceil$ bitli iki asalın çarpımlarının en az $2^{-n^\delta}$ oranındaki bir kısmının iki çarpanını bulmadığını varsayalım. O zaman bir $\varepsilon > 0$ için $\mathrm{P/poly}$ içinde, büyüklüğü $2^{k^\varepsilon}$ olan devrelere karşı sözde rastgele bir aile vardır. (a) @cor:barr-mcsp sonucunun $\mathrm{P}$ yerine $\mathrm{BPP}$ ile de doğru kaldığını gösterin. (b) Şu sonucu çıkarın: $\mathrm{MCSP} \in \mathrm{BPP}$ ise her $\delta > 0$ için, büyüklüğü $2^{n^\delta}$ olan bir devrenin bu çarpımların $2^{-n^\delta}$ oranındaki bir kısmını çarpanlarına ayırdığı sonsuz çoklukta $n$ vardır.
:::

::: exercise exr:barr-np-conp-oracle {level=3}
$\mathrm{P}^A \neq \mathrm{NP}^A \cap \mathrm{coNP}^A$ olan bir $A$ kümesi kurun. (İpucu: $A$'nın her $n \geq 1$ uzunluğunda tam olarak bir kelimesi olsun ve bu kelime $1$ ile başlıyorsa $L_A$, $1^n$'yi içersin. Bazı uzunluklarda kelimeyi @thm:phie-baker-gill-solovay içindeki gibi seçin.)
:::

::: exercise exr:barr-size-random {level=2 compute=true}
(a) `examples/D14/barriers/size.go` içindeki `Size` fonksiyonunu üç değişkenli $256$ tablonun hepsinde kullanın ve @sec:ckts-opening kısmındaki $5, 33, 114, 80, 24$ sayılarını kontrol edin. (b) Üç değişkenli rastgele bir fonksiyonun ortalama büyüklüğü nedir? (c) Rastgele bir fonksiyon hangi olasılıkla en az $x_1 \oplus x_2 \oplus x_3$ kadar kapı gerektirir?
:::

::: exercise exr:barr-lean {level=2 lean=true}
@eq:barr-multilinear içindeki çok doğrusal polinomun her kelimede fonksiyonla aynı değeri aldığını Lean'de ispatlayın. Bir kelime bir `v : Fin n → Bool` dönüşümüdür ve `v i` harfi halkanın $1$ ya da $0$ elemanıdır.

```lean
import Mathlib

open Finset

theorem extension_agrees {R : Type*} [CommRing R] {n : ℕ} (f : (Fin n → Bool) → R)
    (v : Fin n → Bool) :
    (∑ w, f w * ∏ i, (if w i then (if v i then (1 : R) else 0)
      else 1 - (if v i then (1 : R) else 0))) = f v := by
  sorry
```
:::
