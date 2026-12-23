---
title: Doğrulayıcılar ve NP
source: content/D12-algorithms/11-np-reductions/03-npc-np.md
source_hash: "fdc5ee73"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Sertifikalar ve doğrulayıcılar

CLIQUE için polinom zamanlı bir algoritma bilinmiyor. Ama biri $G$ çizgesinin $k$ köşeli bir kliği olduğunu iddia eder ve köşeleri söylerse, bu iddiayı kontrol etmek kolaydır: $k$ farklı köşe olduğunu ve her köşe çiftinin bir ayrıtla birleştiğini test edin. Köşelerin listesi, evet cevabının bir sertifikasıdır. Kontrol hızlıdır ve sertifika kısadır.

::: definition def:npc-verifier (Doğrulayıcı)
İki girdili bir $V$ algoritması ile bir $p$ polinomu şu koşulu sağlıyorsa, bu ikiliye bir $L$ karar problemi için bir **doğrulayıcı** (verifier) denir: $V$, $|x|$'e göre polinom zamanda çalışır ve her $x$ için
$$
x \in L \iff \text{şu koşulu sağlayan bir } y \in \{0, 1\}^* \text{ vardır: } |y| \le p(|x|) \text{ ve } V(x, y) = 1 .
$$
$V(x, y) = 1$ olan bir $y$ dizgisi, $x$ için bir sertifikadır.
:::

::: lean def:npc-verifier
:::

İki yön de önemlidir. Bir evet örneğinin en az bir sertifikası vardır. Bir hayır örneğinin hiç sertifikası yoktur, bu yüzden hiçbir dizgi doğrulayıcıyı kandıramaz. Tanım, bir sertifikanın nasıl bulunacağı hakkında hiçbir şey söylemez.

::: definition def:npc-class-np (NP sınıfı)
Bir doğrulayıcısı olan karar problemlerinin kümesine **NP sınıfı** (class NP) denir.
:::

::: lean def:npc-class-np
:::

Ad, İngilizce “nondeterministic polynomial time” (deterministik olmayan polinom zaman) sözünden gelir. Deterministik olmayan bir Turing makinesinin bir konfigürasyonda birkaç hareketi olabilir ve çalışmalarından biri kabul ederse makine $x$'i kabul eder. Bir problem, ancak ve ancak deterministik olmayan bir makine ona polinom zamanda karar veriyorsa NP içindedir. Sertifika, kabul eden bir çalışmanın seçimlerinin kaydıdır. Bu bölüm, yeni bir makine türü gerektirmeyen doğrulayıcıları kullanır.

## NP içindeki dört problem

@fig:npc-verifier, CLIQUE için doğrulayıcıyı gösteriyor. Sertifikası $k$ köşenin bir listesidir, en çok $n \lceil \log_2 (n + 1) \rceil$ bit. Doğrulayıcı, köşelerin farklı ve ikişer ikişer komşu olduğunu matriste $O(k^2)$ bakışla test eder.

::: figure fig:npc-verifier {fig=d12-npc-verifier width=0.95}
CLIQUE için bir doğrulayıcı. Örnek, bir çizge ve $k = 4$'tür; sertifika 1, 2, 4, 5 listesidir. Doğrulayıcı altı çifti sınırlı sayıda adımda test eder ve evet cevabı verir.
:::

::: algorithm alg:npc-verify-clique (Bir kliği doğrulamak)
Girdi: bir $G$ çizgesi, bir $k$ sayısı ve bir $c$ listesi.

1. eğer $c$'nin $k$ elemanı yoksa: 0 döndürün
2. $c$'deki her $i < j$ konum çifti için:
3. $\quad$ eğer $c_i = c_j$ ise ya da $c_i c_j$, $G$'nin bir ayrıtı değilse: 0 döndürün
4. 1 döndürün
:::

```go file=examples/D12/np/verify.go region=verify-clique
if len(c) != k {
    return false
}
for i, u := range c {
    if u < 0 || u >= len(g) {
        return false
    }
    for _, v := range c[:i] {
        if u == v || !g[u][v] { // distinct and adjacent
            return false
        }
    }
}
return true
```

HAM-CYCLE için sertifika, köşelerin $v_1, \dots, v_n$ sıralamasıdır. Doğrulayıcı, her köşenin bir kez geçtiğini ve $v_{n+1} = v_1$ olmak üzere her $i$ için $v_i v_{i+1}$'in bir ayrıt olduğunu test eder. O zaman bu sıralama bir [[hamiltonian-cycle|Hamilton döngüsüdür]] (@def:hamiltonian-cycle). Bunun için çizgenin en az 3 köşesi olmalıdır.

::: algorithm alg:npc-verify-hamiltonian (Bir Hamilton döngüsünü doğrulamak)
Girdi: $n \ge 3$ köşeli bir $G$ çizgesi ve $n$ uzunluğunda bir $c$ listesi.

1. $i = 1, \dots, n$ için:
2. $\quad$ eğer $c_i$ daha önce görüldüyse: 0 döndürün
3. $\quad$ $c_i$'yi görüldü diye işaretleyin; $c_{n+1} = c_1$ olmak üzere eğer $c_i c_{i+1}$ bir ayrıt değilse: 0 döndürün
4. 1 döndürün
:::

```go file=examples/D12/np/verify.go region=verify-hamiltonian
n := len(g)
if n < 3 || len(c) != n {
    return false
}
seen := make([]bool, n)
for i, v := range c {
    if v < 0 || v >= n || seen[v] {
        return false
    }
    seen[v] = true
    if !g[v][c[(i+1)%n]] {
        return false
    }
}
return true
```

SUBSET-SUM için sertifika, $S$ indis kümesidir. Doğrulayıcı $i \in S$ için $a_i$'leri toplar ve toplamı $t$ ile karşılaştırır. Toplamın bit sayısı, en büyük $a_i$'ninkinden en çok $\log_2 n$ fazladır, bu yüzden toplamalar girdinin büyüklüğüne göre polinom zaman alır.

::: algorithm alg:npc-verify-subset-sum (Bir alt küme toplamını doğrulamak)
Girdi: $a_1, \dots, a_n$ sayıları, bir $t$ hedefi ve bir $c$ indis listesi.

1. $\sigma = 0$ olsun; $c$'deki her $i$ için:
2. $\quad$ eğer $i$, $\{1, \dots, n\}$ içinde değilse ya da $c$'de daha önce geçtiyse: 0 döndürün
3. $\quad$ $\sigma = \sigma + a_i$ olsun
4. eğer $\sigma = t$ ise 1, değilse 0 döndürün
:::

```go file=examples/D12/np/verify.go region=verify-subset-sum
used := make([]bool, len(a))
sum := 0
for _, i := range c {
    if i < 0 || i >= len(a) || used[i] {
        return false
    }
    used[i] = true
    sum += a[i]
}
return sum == t
```

Dördüncü problem COMPOSITE'tir: ikili düzende yazılmış, $x \ge 4$ olan bileşik sayıların kümesi. Sertifika, $1 < d < x$ olan bir $d$ bölenidir. Doğrulayıcı $x$'i $d$'ye böler ve kalanın 0 olduğunu test eder. $N$ bitlik sayıların uzun bölmesi $O(N^2)$ bit işlemi alır, bu yüzden COMPOSITE, NP içindedir. Tümleyeni olan asal sayıların da kısa sertifikaları vardır ama bunları bulmak daha zordur. Bölümün sonundaki Bağlantı kısmı onları verir.

`np_test.go` içindeki testler, her doğrulayıcının doğru bir sertifikayı kabul ettiğini ve değiştirilmiş sertifikaları reddettiğini kontrol eder: tekrarlanan bir köşe, eksik bir ayrıt, iki kez kullanılan bir indis. CLIQUE için, rastgele çizgelerde doğrulayıcıyı doğrudan bir testle karşılaştırırlar.

## P, NP ve EXP

::: theorem thm:npc-p-in-np (P, NP içindedir) {lean="none: the proof turns a decider into a verifier that ignores the certificate, and Mathlib has no composition of machines with several stacks"}
$\mathrm{P} \subseteq \mathrm{NP}$.
:::

::: proof
Bir $M$ makinesi $L$'ye polinom zamanda karar versin. $V(x, y)$, $M$'yi $x$ üzerinde çalıştırsın ve $y$'yi yok saysın, ayrıca $p = 0$ olsun. O zaman $V$ polinom zamanda çalışır. $x \in L$ ise boş dizgi bir sertifikadır. $x \notin L$ ise her $y$ için $V(x, y) = 0$ olur.
:::

EXP, bir makinenin bir $k$ sabiti için $O(2^{n^k})$ zamanda karar verdiği problemlerin kümesi olsun. Sertifikalar, NP için bir sınır verir.

::: theorem thm:npc-np-in-exp (NP, EXP içindedir) {lean="none: the proof runs the verifier on every certificate, and Mathlib has no composition of machines with several stacks"}
$\mathrm{NP} \subseteq \mathrm{EXP}$.
:::

::: proof
$V$ ve $p$, $L$ için bir doğrulayıcı olsun ve $V$, $n$ uzunluğundaki $x$ girdilerinde en çok $q(n)$ adım alsın. $x$ girdisinde, uzunluğu en çok $p(n)$ olan her $y$ dizgisi için $V(x, y)$'yi çalıştırın ve bir çalışma 1 döndürürse kabul edin. @def:npc-verifier gereğince bu, $L$'ye karar verir. $2^{p(n) + 1} - 1$ tane $y$ dizgisi vardır ve her çalışma $q(n)$ adım artı $y$'yi yazma süresi alır. Toplam $O(2^{p(n) + 1} (q(n) + p(n)))$'dir ve bu uygun bir $k$ için $O(2^{n^k})$'dir.
:::

NP içindeki çoğu problem için bilinen en iyi algoritma, üstel ifadenin tabanındaki iyileştirmeler farkıyla, bütün sertifikaların taranmasıdır. Bir örnek, $(n - 1)!$ tura karşı @thm:dyp-held-karp içindeki $O(2^n n^2)$ adımlık tablodur. $\mathrm{P} = \mathrm{NP}$ olup olmadığı açık bir sorudur. Çoğu araştırmacı $\mathrm{P} \ne \mathrm{NP}$ olduğuna, yani bir sertifikayı bulmanın onu kontrol etmekten çok daha zor olabileceğine inanır [@fortnow2009].

::: check chk:npc-np
1. @fig:npc-verifier içindeki çizgenin bir Hamilton döngüsü olduğuna dair bir sertifika verin.
2. “$G$ çizgesinin $k$ köşeli bir bağımsız kümesi var mı” problemi için sertifika nedir? Ne uzunluktadır?
3. SUBSET-SUM'ın $(3, 34, 4, 12, 5, 2;\ 9)$ örneği için iki sertifika verin.
:::
