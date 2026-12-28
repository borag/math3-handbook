---
title: Alıştırmalar
source: content/C9-cryptography/09-zero-knowledge/exercises.md
source_hash: "cd24d836"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:zkpf-hand-run {level=1}
$G_0$, $0, 1, 2, 3$ yolu olsun ve $i$ köşesini $i$ yerindeki sayıya gönderen $\sigma = (2, 0, 3, 1)$ ile $G_1 = \sigma(G_0)$ olsun. Kısım 9.2'deki çizge izomorfizması ispatının bir turunu $\pi = (3, 1, 0, 2)$ ile elle çalıştırın. $G_1$'in ve $H = \pi(G_0)$'ın kenarlarını listeleyin. $c = 0$ ve $c = 1$ için ispatlayıcının cevabını verin ve ikisini de kontrol edin.
:::

::: exercise exr:zkpf-pedersen-open {level=1}
Örnek grupta, $g = 4$ ve $h = 9$ ile, @eq:zkpf-pedersen içindeki $\mathrm{Com}(3; 10)$, $\mathrm{Com}(4; 20)$ ve $\mathrm{Com}(7; 30)$ değerlerini hesaplayın. İlk ikisinin çarpımının üçüncüsü olduğunu kontrol edin ve nedenini açıklayın.
:::

::: exercise exr:zkpf-rounds {level=1}
Kısım 9.4'teki 3 renkle boyama ispatı 15 kenarlı bir çizge üzerinde çalışıyor. Sağlamlık hatasını $2^{-20}$'nin altına indiren en küçük tur sayısını bulun. @ex:zkpf-petersen içinde $2^{-40}$ için bulunan 402 turla karşılaştırın.
:::

::: exercise exr:zkpf-leak {level=2}
İzomorf olmayan çizgeler için ispatta (@prop:zkpf-non-isomorphism) bir $\mathcal{V}^*$ doğrulayıcısı, tavsiyesi olarak bir $H$ çizgesi alıyor. $\pi(G_b)$ yerine $H$'yi gönderiyor.

1. $H$, $G_0$'a ya da $G_1$'e izomorf olduğunda $\mathcal{V}^*$ dürüst ispatlayıcının cevabından ne öğrenir?
2. $\mathcal{V}^*$ için @def:zkpf-zero-knowledge tanımının mükemmel ya da istatistiksel anlamında bir simülatör bulunduğunu varsayın. Bunun, izomorf olmayan $G_0, G_1$ ve bunlardan birine izomorf bir $H$ çizgesi için hangisi olduğunu, ihmal edilebilir bir olasılık dışında bulan, beklenen süresi polinom olan bir algoritma verdiğini gösterin.
:::

::: exercise exr:zkpf-parallel {level=2}
Çizge izomorfizması ispatının $k$ turunu bir kerede çalıştırın: ispatlayıcı $H_1, \dots, H_k$ gönderir, doğrulayıcı $c \in \{0, 1\}^k$ gönderir ve ispatlayıcı her kopyayı cevaplar. İzomorf olmayan çizgeler için her ispatlayıcının en çok $2^{-k}$ olasılıkla geçtiğini gösterin.
:::

::: exercise exr:zkpf-not-both {level=2}
@prop:zkpf-not-both önermesini ispatlayın. Birinci kısım için, sınırsız saldırgan $m$ için dürüst olarak taahhütte bulunsun ve ikinci bir açılış arasın. Gizleyicilik mükemmel olduğunda böyle bir açılış neden var olmalıdır?
:::

::: exercise exr:zkpf-elgamal-commitment {level=2}
$h$ grupta düzgün dağılımlı olmak üzere, @eq:zkpf-elgamal-commitment içindeki $\mathrm{Com}_h(m; r) = (g^r, g^m h^r)$ kutusunu ele alın.

1. Mükemmel bağlayıcı olduğunu gösterin.
2. Gizleyicilik oyunundaki avantajı $\delta$ olan bir saldırganı, karar Diffie-Hellman problemi (@def:dlgc-ddh) için avantajı $\delta$ olan bir ayırt ediciye dönüştürün.
:::

::: exercise exr:zkpf-dleq {level=2}
Kontrolü @eq:zkpf-dleq olan eşit logaritmalar protokolünün bir Sigma protokolü (@def:zkpf-sigma) olduğunu ispatlayın. Çıkarıcıyı ve simülatörü verin.
:::

::: exercise exr:zkpf-or {level=2}
@prop:zkpf-or önermesini ispatlayın. Tamlığı, $e \ne e'$ olan iki konuşma kaydından özel sağlamlığı ve simülatörü gösterin. Sonra dürüst bir çalıştırmanın konuşma kayıtlarının dağılımının $b = 0$ ve $b = 1$ için aynı olduğunu gösterin.
:::

::: exercise exr:zkpf-schwartz-zippel {level=2}
@lem:zkpf-schwartz-zippel lemmasını, değişkenlerin $m$ sayısı üzerinde tümevarımla ispatlayın. $f_k \ne 0$ olmak üzere $f = \sum_{i=0}^{k} f_i X_m^i$ yazın ve $f = 0$ olayını, ilk $m - 1$ koordinatta $f_k = 0$ olup olmadığına göre ayırın.
:::

::: exercise exr:zkpf-compute {level=2}
$G_0$'ın $0, 1, 2, 3$ yolu ve $\sigma = (2, 0, 3, 1)$ olduğu durumda @alg:zkpf-isomorphism simülatörü için bir program yazın. Doğrulayıcı ancak ve ancak $H$, $01$ kenarını içeriyorsa $c = 1$ sorsun. 10 000 tur yapın ve denemeleri sayın. Bir turdaki ortalama deneme sayısını ve 12 $H$ kopyasının her biriyle biten turların sayısını beklediğiniz değerlerle karşılaştırın.
:::

::: exercise exr:zkpf-squares {level=3}
$N$, tek sayı olan, birbirinden farklı iki asalın çarpımı olsun. Önerme, $N$ modülünde tersinir olan ve bir kare olan bir $x$ elemanı, tanık ise $w^2 \equiv x$ olan bir $w$ olsun. İspatlayıcı, düzgün dağılımlı, tersinir bir $k$ için $a = k^2$ gönderir. Doğrulayıcı $c \in \{0, 1\}$ gönderir ve ispatlayıcı $z = k w^c$ cevabını verir. Doğrulayıcı $x$ ve $a$'nın tersinir olduğunu ve $z^2 \equiv a x^c$ olduğunu kontrol eder.

1. Turu $N = 77$, $w = 10$, $k = 4$ ve $c = 1$ ile çalıştırın.
2. Özel sağlamlığı gösterin ve Kısım 9.2'deki gibi bir simülatör verin.
3. Art arda $k$ turun, sağlamlık hatası $2^{-k}$ olan mükemmel bir sıfır bilgi ispatı verdiğini gösterin.
:::

::: exercise exr:zkpf-weak-fs {level=3}
@ex:zkpf-weak-fs örneğini genelleştirin. Eşit logaritmalar ispatının özeti yalnızca $(a_1, a_2)$'yi alsın.

1. $e = H(a_1, a_2) \ne 0$ olan her $k_1 \ne k_2$ ve $z$ için örnekteki hilecinin, $\log_g A \ne \log_h B$ olan ve kontrolden geçen bir $(A, B)$ bulduğunu gösterin.
2. @thm:zkpf-fiat-shamir içindeki sağlamlık ispatının neden $H$'nin girdisinde $x$'e ihtiyaç duyduğunu açıklayın.
:::

::: exercise exr:zkpf-vote {level=3}
Üç seçmen @ex:zkpf-vote içindeki $h = 1777 = 4^{456}$ anahtarını kullanıyor. $r = 300, 17, 600$ ile $1, 0, 1$ oylarını veriyorlar.

1. @eq:zkpf-vote içindeki üç kutuyu ve çarpımlarını hesaplayın.
2. Otorite $x = 456$ değerini biliyor. Çarpımın şifresini çözün ve oyların toplamını bulun.
3. Otorite, çarpım kutusunun $D = C_1^x$ değerini yayımlıyor. Eşit logaritmalar hakkındaki hangi önerme $D$'nin doğru olduğunu gösterir ve neden $x$'i göstermez?
:::

::: exercise exr:zkpf-naor {level=3}
@prop:zkpf-naor önermesini ispatlayın. Gizleyicilik için, $G(s)$ yerine düzgün dağılımlı bir kelime koyan bir hibritle, gizleyicilik oyunundaki bir saldırganı $G$ üreteci için bir ayırt ediciye dönüştürün.
:::

::: exercise exr:zkpf-gmw-parallel {level=4}
Kısım 9.4'teki 3 renkle boyama ispatını paralel $k$ kopyayla ele alın: bütün kutular tek bir mesajda, sonra $k$ kenar, sonra $k$ açılış.

1. Sağlamlık hatasının $(1 - 1/\lvert E \rvert)^k$ olduğunu gösterin.
2. Kutular @thm:zkpf-coloring içindeki gibi olsun. Paralel biçimin dürüst doğrulayıcı için hesaplamalı sıfır bilgili olduğunu gösterin.
3. @thm:zkpf-coloring simülatörünün, kenarlarını kutulardan hesaplayan bir doğrulayıcı için neden yaklaşık $\lvert E \rvert^k$ deneme gerektirdiğini açıklayın.
:::

::: exercise exr:zkpf-bulletproofs {level=4}
Bir ispatlayıcı, taahhüt edilmiş bir $v$ sayısının $[0, 2^n)$ içinde bulunduğunu göstermek istiyor.

1. $\mathbf{a}$, $v$'nin $n$ ikilik basamağının vektörü olsun. $\mathbf{2}^n = (1, 2, \dots, 2^{n-1})$ olmak üzere $v = \langle \mathbf{a}, \mathbf{2}^n \rangle$ olduğunu ve her $i$ için $a_i (a_i - 1) = 0$ olduğunu gösterin.
2. Bir $i$ için $a_i (a_i - 1) \ne 0$ ise düzgün dağılımlı bir $y \in \mathbb{Z}/q\mathbb{Z}$ için $\sum_i y^i a_i (a_i - 1) = 0$ olması olasılığının en çok $n/q$ olduğunu gösterin.
3. Bir aralık ispatı, sabit sayıda grup elemanı ve sayı gönderir, sonra $n$ uzunluğundaki vektörler üzerinde @alg:zkpf-inner-product algoritmasını çalıştırır. Grup elemanlarını sayın ve her $a_i$'nin 0 ya da 1 olduğunun @alg:zkpf-or ile verilen $n$ ispatıyla karşılaştırın.
:::

::: exercise exr:zkpf-lean {level=2 lean=true}
@lem:zkpf-schwartz-zippel, sonlu bir cisim üzerinde tek değişken için, sıfırdan farklı ve derecesi $d$ olan bir polinomun en çok $d$ sıfırı olduğunu söyler. Bunu Lean'de ispatlayın. Mathlib'de, köklerin çoklu kümesinin en çok `p.natDegree` elemanı olduğunu söyleyen `Polynomial.card_roots'` vardır.

```lean
example {F : Type*} [Field F] [Fintype F] [DecidableEq F]
    (p : Polynomial F) (hp : p ≠ 0) :
    (Finset.univ.filter (fun x => p.eval x = 0)).card ≤ p.natDegree := by
  sorry
```
:::
