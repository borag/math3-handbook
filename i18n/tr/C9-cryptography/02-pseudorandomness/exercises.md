---
title: Alıştırmalar
source: content/C9-cryptography/02-pseudorandomness/exercises.md
source_hash: "fd09af30"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:owfn-taps {level=1}
Uzunluğu 4 olan bir kaydırma yazmacı $10001111$ bitlerini veriyor ve bitleri, $\mathbb{F}_2$ üzerinde $n = 4$ ile @eq:owfn-recurrence eşitliğini sağlıyor. @ex:owfn-register içindeki gibi $c_0, c_1, c_2, c_3$'ü bulun ve sonraki dört biti öngörün. Dizinin periyodu nedir?
:::

::: exercise exr:owfn-integer-square {level=1}
$\lambda$ bitlik bir $x$ kelimesini $0 \le x < 2^\lambda$ olan bir sayı olarak okuyun ve $f(x)$, hiçbir modül olmadan, $x^2$ tam sayısının ikili yazılışı olsun. Her zaman kazanan ve $2^\lambda$'dan küçük sayıların en çok $\lambda$ kez karesini almayı gerektiren bir ters çevirici verin. Bu ters çevirici $x \mapsto x^2 \bmod N$ için neden başarısız olur?
:::

::: exercise exr:owfn-feistel-numbers {level=1}
0'dan 15'e kadar iki sayı olarak yazılan 8 bitlik blokları, 16 modülünde, bu sırayla uygulanan $g_1(r) = 3r + 1$ ve $g_2(r) = r^2 + 5$ tur fonksiyonlarıyla alın. $(6, 11)$ bloğunu iki turla şifreleyin ve sonucun şifresini @eq:owfn-feistel-inverse ile çözün. $g_2$, $\{0, \ldots, 15\}$'ten kendi üzerine birebir örten midir?
:::

::: exercise exr:owfn-feistel {level=2}
@prop:owfn-feistel önermesini ispatlayın. Sonra $\Phi_{f_r} \circ \cdots \circ \Phi_{f_1}$ ağının tersinin $\tau\, \Phi_{f_1} \circ \cdots \circ \Phi_{f_r}\, \tau$ olduğunu gösterin: tur fonksiyonları ters sırada olan aynı devre, iki yer değiştirmenin arasında.
:::

::: exercise exr:owfn-two-rounds {level=2}
@prop:owfn-two-rounds önermesini ispatlayın. Madde 2 için $L \ne L'$ olmak üzere $(L, R)$ ve $(L', R)$ sorgularını sorun. Düzgün dağılımlı bir permütasyonun testinizi hangi olasılıkla geçtiğini kesin olarak hesaplayın.
:::

::: exercise exr:owfn-switching {level=2}
@lem:owfn-switching lemmasını ispatlayın. Her sorguyu düzgün dağılımlı bir $y$ kelimesiyle cevaplayın. Permütasyonun dünyasında, $y$ daha önce bir cevap olmuşsa, kullanılmamış değerler arasından düzgün dağılımlı yeni bir kelime çekin. @lem:secd-difference lemmasını kullanın ve bütün sorguların farklı olduğunu neden varsayabileceğinizi açıklayın.
:::

::: exercise exr:owfn-copy-bit {level=2}
$G$, uzatması $\ell$ olan güvenli bir sözde rastgele üreteç olsun ve $w_1$, $w = G(s)$'nin ilk biti olmak üzere $G'(s) = G(s) \,\|\, w_1$ olsun. $G'$'ye karşı avantajı $\frac12$ olan bir ayırt edici verin. Daha genel olarak, $w$'den polinom zamanda hesaplanan hiçbir $\beta(w)$ biti için $G(s) \,\|\, \beta(G(s))$'nin güvenli olmadığını gösterin.
:::

::: exercise exr:owfn-generator-one-way {level=2}
$G$, uzatması $2\lambda$ olan güvenli bir sözde rastgele üreteç olsun. $G$'nin, $\lambda$ bitten $2\lambda$ bite bir fonksiyon olarak, tek yönlü bir fonksiyon olduğunu gösterin. Kesin biçimiyle: bir $\mathcal{A}$ ters çeviricisi, $\mathrm{Adv}(\mathcal{D}) \ge \Pr[\mathcal{A} \text{ kazanır}] - 2^{-\lambda}$ olan bir $\mathcal{D}$ ayırt edicisi verir.
:::

::: exercise exr:owfn-prefix {level=2}
$G = G_0 \,\|\, G_1$ girdisini iki katına çıkarsın ve $F$, @alg:owfn-ggm ile, $1 \le \lvert x \rvert \le n$ olan bütün $x$ kelimeleri üzerinde tanımlansın.

1. İki sorgulu ve avantajı en az $1 - 2^{-\lambda}$ olan bir saldırgan verin.
2. @thm:owfn-ggm ispatı bu $F$ için nerede bozulur?
3. $\lvert x \rvert \le n - 1$ için $e(x) = x\,1\,0^{n - 1 - \lvert x \rvert}$ olsun. $e$'nin birebir olduğunu ve $F$ tam $n$ bitlik kelimeler üzerinde alındığında $x \mapsto F_k(e(x))$'in $n$'den az bitli bütün kelimeler üzerinde sözde rastgele olduğunu gösterin.
:::

::: exercise exr:owfn-affine {level=2}
Her tur fonksiyonu $\mathbb{F}_2$ üzerinde afin olsun: $M_i$ bitlerden oluşan bir $n \times n$ matrisi ve $c_i$ bir kelime olmak üzere $f_i(R) = M_i R \oplus c_i$.

1. Tur sayısı ne olursa olsun, turları böyle olan her Feistel ağının bütün $x$ ve $y$ blokları için $P(x \oplus y) = P(x) \oplus P(y) \oplus P(0)$ eşitliğini sağladığını gösterin.
2. Bu ağların hepsine karşı dört sorgulu ve avantajı $1 - 1/(2^{2n} - 3)$ olan bir saldırgan verin.
3. Bu neden @thm:owfn-luby-rackoff ile çelişmez?
:::

::: exercise exr:owfn-stretch {level=3}
@prop:owfn-stretch önermesini, metnin ondan sonra betimlediği hibritlerle ispatlayın. $\mathcal{B}$'nin $G$'yi en çok $\ell - 1$ kez çalıştırdığını ve avantajının tam olarak $\mathrm{Adv}(\mathcal{D})/\ell$ olduğunu kontrol edin.
:::

::: exercise exr:owfn-first-bit {level=3}
$h$ ve $g$ tek yönlü fonksiyonlar olsun.

1. @pit:owfn-hides içindeki $f(x_1, x_2) = (x_1, h(x_2))$'nin tek yönlü olduğunu ve girdisinin ilk bitinin çekirdek bit olmadığını gösterin.
2. Düzgün dağılımla çekilen $x \in \{0, 1\}^n$ ve $a \in \{1, \ldots, n\}$ ile $(x, a)$ girdileri üzerinde $f(x, a) = (g(x), a, x_a)$ olsun. $f$'nin tek yönlü olduğunu ve her $i$ için bir saldırganın $x_i$'yi $f(x, a)$'dan $1/(2n)$ avantajla tahmin ettiğini gösterin.
:::

::: exercise exr:owfn-inner-loop {level=3}
$x \in \{0, 1\}^n$ sabit olsun ve bir kâhin, $r$ kelimelerinin en az $\%90$'ı için $\langle x, r \rangle$ değerini doğru cevaplasın.

1. Düzgün dağılımlı bir $r$ için, $r$'ye ve $r \oplus e_i$'ye verilen cevapların xor'unun en az $0.8$ olasılıkla $x_i$ olduğunu gösterin.
2. Her $i$ için bağımsız $k$ tane $r$ kelimesi ve $k$ xor'un çoğunluk oyunu alın. @thm:secd-amplify ile, $n$ bitin hepsinin en az $0.9$ olasılıkla doğru olduğu bir $k$ bulun. $n = 128$ için $k$'yi ve soru sayısını hesaplayın.
3. $\varepsilon \le \frac14$ olmak üzere, kelimelerin yalnızca $\frac12 + \varepsilon$ kadarı için haklı olan bir kâhinde aynı döngü neden başarısız olur?
:::

::: exercise exr:owfn-three-rounds {level=3}
$E$, $2n$ bitlik bloklar üzerinde, tur fonksiyonları herhangi olan üç turlu bir Feistel ağı olsun.

1. $L_1 \ne L_2$ olmak üzere $(L_1, R)$ ve $(L_2, R)$'yi sorun; cevaplar $(Y_1, Z_1)$ ve $(Y_2, Z_2)$ olsun. Sonra $(Y_2, Z_2 \oplus L_1 \oplus L_2)$ ters sorgusunu sorun. Cevabının sağ yarısının $R \oplus Y_1 \oplus Y_2$ olduğunu gösterin.
2. Düzgün dağılımlı bir permütasyonun bu testi en çok $3 \cdot 2^{-n}$ olasılıkla geçtiğini gösterin. Demek ki üç tur güçlü bir sözde rastgele permütasyon değildir.
3. Dört turla cevap $(Z, Y \oplus f_4(Z))$'dir. Saldırının orada neden başarısız olduğunu açıklayın.
:::

::: exercise exr:owfn-discrete-log {level=4 source=blummicali1984}
$p$, tek sayı olan bir asal ve $g$ onun bir ilkel kökü olsun; tersinir her elemanı $0 \le x \le p - 2$ ile $y = g^x$ olarak yazın. $x \ge (p - 1)/2$ ise $h(x) = 1$, değilse $h(x) = 0$ olsun. Blum ve Micali, ayrık logaritma zorsa $h$'nin $x \mapsto g^x \bmod p$'nin bir çekirdek biti olduğunu ispatladı [@blummicali1984].

1. @thm:qres-euler-criterion ile, $x$'in son bitini $y$'den bulmanın kolay olduğunu gösterin.
2. $0 \le t < (p - 1)/2$ olmak üzere $y = g^{2t}$ olsun. $y$'nin iki karekökünün $g^t$ ve $g^{t + (p - 1)/2}$ olduğunu ve $h$'nin onları birbirinden ayırt ettiğini gösterin.
3. Bir kâhin $h(x)$'i $y$'den hatasız hesaplasın. Yaklaşık $\log_2 p$ soruyla, @alg:qres-sqrt ile alınan kareköklerle ve madde 1 ile $x$'in tamamını bulun.
4. Kâhin tersinir elemanların yalnızca $\frac12 + \varepsilon$ kadarı için haklı olsun. Rastgele $c$ için $y g^{c}$ sorularının neden yardımcı olduğunu ve hangi güçlüğün kaldığını açıklayın.
:::

::: exercise exr:owfn-weak-strong {level=4 source=goldreich2001}
@prop:owfn-weak-strong önermesini [@goldreich2001, Kısım 2.3] içindeki gibi ispatlayın. $\mathcal{A}$, sonsuz çoklukta $\lambda$ için $g$'nin tersini $\delta \ge 1/q(\lambda)$ olasılıkla bulsun. Bir $i$ yeri için, $i$ yerinde $f(x)$, başka yerlerde düzgün dağılımlı kelimelerin $f$ değerleri bulunan sıralı $t$-linin tersi en az $1/(2t\,q(\lambda))$ olasılıkla bulunuyorsa $x$'e iyi deyin.

1. $f$ için, her iyi $x$'te en az $1 - e^{-\lambda}$ olasılıkla başarılı olan bir ters çevirici verin.
2. $\lambda$ büyük olduğunda, bu $\lambda$'lar için iyi kelimelerin olasılığının en az $1 - 1/(2p(\lambda))$ olduğunu gösterin. $\Pr[\mathcal{A} \text{ kazanır}]$'ı, en az bir $x_i$'nin kötü olduğu ve hepsinin iyi olduğu durumlarla sınırlayın.
3. $g$'nin tek yönlü olduğu sonucuna varın.
:::

::: exercise exr:owfn-compute {level=2 compute=true}
`prng` paketinin `BBS`, `StatePeriod` ve `BitPeriod` fonksiyonları, @alg:owfn-bbs üretecini ve periyotlarını hesaplar. $N = 1\,050\,589$ alın.

1. 2024 tohumu için durumların ve bitlerin periyodunu bulun ve bir periyottaki birleri sayın.
2. 2'den 1000'e kadar her tohum için `StatePeriod` fonksiyonunu çalıştırın. Hangi periyotlar kaç kez ortaya çıkar?
3. Periyotları @ex:owfn-bbs içindeki mertebelerle açıklayın. Neden hiçbir tohum 25 908'in üzerinde bir periyot vermez?
:::

::: exercise exr:owfn-lean {level=2 lean=true}
Yarım bir bloğu bir `Fin n → Bool` fonksiyonu olarak, xor'u da her yer için `xor` olarak yazın. @eq:owfn-feistel turu, $(L, R) \mapsto (L \oplus f(R), R)$ dönüşümünden sonra iki yarının yer değiştirmesidir. Lean'de bu dönüşümün bir involüsyon olduğunu ve turun birebir örten olduğunu ispatlayın. Mathlib'de `Bool.xor_self`, `Function.Involutive.bijective` ve `Prod.swap_bijective` vardır.

```lean
example {n : ℕ} (f : (Fin n → Bool) → (Fin n → Bool)) :
    Function.Involutive (fun p : (Fin n → Bool) × (Fin n → Bool) =>
      ((fun i => xor (p.1 i) (f p.2 i)), p.2)) := by
  sorry

example {n : ℕ} (f : (Fin n → Bool) → (Fin n → Bool)) :
    Function.Bijective (fun p : (Fin n → Bool) × (Fin n → Bool) =>
      (p.2, (fun i => xor (p.1 i) (f p.2 i)))) := by
  sorry
```
:::
