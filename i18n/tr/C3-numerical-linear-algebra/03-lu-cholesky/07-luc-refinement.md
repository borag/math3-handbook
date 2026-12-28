---
title: Karma duyarlıkta yinelemeli iyileştirme
source: content/C3-numerical-linear-algebra/03-lu-cholesky/07-luc-refinement.md
source_hash: "1d01c51a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

C1, hesaplanan düzeltmeler sabit bir bağıl doğrulukta iyi olduğunda [[iterative-refinement|yinelemeli iyileştirmenin]] yakınsadığını ispatladı (@thm:dls-refinement). Ayrıca ayrışımın çarpanlarının, işlemin geri kalanından daha düşük bir duyarlıktan gelebileceğini belirtti. Bu kısım o notu kesin hâle getirir. Amaç hızdır: ayrışım $\frac{2}{3} n^{3}$ flop tutar, iyileştirmenin her adımı ise yalnızca $O(n^{2})$ flop tutar.

Tek duyarlığın birim yuvarlaması $u_f = 2^{-24} \approx 6.0 \cdot 10^{-8}$'dir (@sec:bks-precision). Tek duyarlıkta LU çoğu işlemcide yaklaşık iki kat hızlı çalışır. Yarım duyarlık, bunun için yapılmış donanımda daha da hızlıdır.

## Yöntem

::: algorithm alg:luc-mixed-refinement (Çarpanlar düşük duyarlıkta iken iyileştirme)
1. $P A = L U$ ayrışımını $u_f$ duyarlığında hesaplayın
2. $L U x_0 = P b$ sistemini $u_f$ duyarlığında çözün
3. $k = 0, 1, 2, \dots$ için:
4. | $r_k \leftarrow b - A x_k$ (çalışma duyarlığı $u$ ile)
5. | $L U d_k = P r_k$ sistemini $u_f$ duyarlığında çözün
6. | $x_{k + 1} \leftarrow x_k + d_k$ (çalışma duyarlığı $u$ ile)
:::

`lu` paketinin `Refine` fonksiyonu $u_f$'yi tek duyarlık, $u$'yu çift duyarlık olarak alır. $A$'yı tek duyarlığa yuvarlar, tek duyarlıkta kısmi pivotlama ile ayrıştırır ve $A$, $b$ ile yinelemeleri çift duyarlıkta tutar.

## Yakınsama

C1'deki teorem kesin bir güncelleme varsaymıştı. Burada güncelleme çalışma duyarlığında yuvarlanır ve teoreme bir terim daha gerekir.

::: theorem thm:luc-mixed-refinement (Kesin olmayan güncellemeyle iyileştirme)
$A$ tersinir olsun, $Ax = b$ olsun ve $\lVert \cdot \rVert$ bir operatör normu olsun. Her adımda hesaplanan düzeltmenin $(A + E_k) d_k = r_k + f_k$ eşitliğini sağladığını varsayın. Burada $r_k = b - A x_k$ kesin artıktır. Hesaplanan güncellemenin $x_{k + 1} = x_k + d_k + g_k$ olduğunu ve her $k$ için şu eşitsizliklerin geçerli olduğunu da varsayın:
$$ \lVert A^{-1} E_k \rVert \le \eta < \tfrac{1}{2} , \qquad \lVert A^{-1} f_k \rVert \le \varphi , \qquad \lVert g_k \rVert \le \psi . $$
O zaman $e_k = x_k - x$ hataları şunu sağlar:
$$ \lVert e_{k + 1} \rVert \le \frac{\eta}{1 - \eta} \lVert e_k \rVert + \frac{\varphi}{1 - \eta} + \psi , \qquad \limsup_{k \to \infty} \lVert e_k \rVert \le \frac{\varphi + (1 - \eta) \psi}{1 - 2 \eta} . $$ {#eq:luc-mixed-refinement}
:::

::: proof
$F = A^{-1} E_k$ diyelim. Böylece $A + E_k = A (I + F)$ olur ve $\lVert F \rVert \le \eta < 1$ sağlanır. Neumann serisine göre $I + F$ tersinirdir ve $\lVert (I + F)^{-1} \rVert \le 1/(1 - \eta)$ olur. @thm:dls-refinement ispatı $e_k + d_k = (I + F)^{-1} A^{-1} (E_k e_k + f_k)$ olduğunu gösterir. $e_{k + 1} = e_k + d_k + g_k$ olduğundan şunu buluruz:
$$ \lVert e_{k + 1} \rVert \le \frac{\eta \lVert e_k \rVert + \varphi}{1 - \eta} + \psi . $$
$c = \eta/(1 - \eta)$ ve $\beta = \varphi/(1 - \eta) + \psi$ diyelim. $\eta < \frac{1}{2}$ olduğundan $c < 1$ olur ve tümevarımla şunu buluruz:
$$ \lVert e_k \rVert \le c^{k} \lVert e_0 \rVert + \beta (1 + c + \dots + c^{k - 1}) . $$
İlk terim 0'a yakınsar, toplam ise $\beta/(1 - c)$ değerine yakınsar. $1 - c = (1 - 2\eta)/(1 - \eta)$ olduğundan şunu buluruz:
$$ \frac{\beta}{1 - c} = \Bigl( \frac{\varphi}{1 - \eta} + \psi \Bigr) \frac{1 - \eta}{1 - 2 \eta} = \frac{\varphi + (1 - \eta) \psi}{1 - 2 \eta} . $$
:::

::: lean thm:luc-mixed-refinement
:::

Şimdi @alg:luc-mixed-refinement için büyüklükleri $\infty$-normunda yerine koyalım.

- **Çözüm adımı.** $A$'nın tek duyarlığa yuvarlanması her elemanı en çok $u_f$ bağıl miktarda değiştirir. $u_f$ duyarlığında @thm:dls-wilkinson gereğince hesaplanan çarpanlarla yapılan çözüm, $\lvert E_k \rvert \le u_f \lvert A \rvert + \gamma_{3n}^{f} P^{\mathsf T} \lvert \hat{L} \rvert \lvert \hat{U} \rvert$ olan bir $A + E_k$ matrisi için kesindir. Burada $\gamma^{f}$, @sec:bks-model içindeki $\gamma$'dır ve $u$ yerine $u_f$ kullanılmıştır. $r_k$'nın tek duyarlığa yuvarlanması her elemanda en çok $u_f$ bağıl değişimdir ve aynı yolla $E_k$'ye katılabilir. Böylece $\eta \le c_n u_f \kappa_\infty(A)$ olur. Burada $c_n$, $n$ ile ve $\rho_n$ büyüme çarpanıyla artar.
- **Artık.** Çift duyarlıkta hesaplanan artığın hatası $\lvert f_k \rvert \le \gamma_{n + 1} (\lvert b \rvert + \lvert A \rvert \lvert x_k \rvert)$'dir. $x_k$ değeri $x$'e yakın olduğundan ve $\lvert b \rvert \le \lvert A \rvert \lvert x \rvert$ olduğundan, @def:cond-skeel içindeki bileşen bazında koşul sayısı $\varphi \approx 2 \gamma_{n + 1} \operatorname{cond}(A, x) \lVert x \rVert_\infty$ verir.
- **Güncelleme.** Toplamın yuvarlanması $\lvert g_k \rvert \le u \lvert x_{k + 1} \rvert$ verir, dolayısıyla $\psi \approx u \lVert x \rVert_\infty$ olur.

Yöntem, $c_n u_f \kappa_\infty(A) < \frac{1}{2}$ olduğunda yakınsar. Küçük $n$ için bu, $u_f \kappa(A)$'nın 1'in hayli altında olmasını ister. Her adım hatayı en çok yaklaşık $c_n u_f \kappa(A)$ ile çarpar. Limit, bağıl olarak $2 \gamma_{n + 1} \operatorname{cond}(A, x) + u$ büyüklüğündedir. Bu, çift duyarlıkta geriye doğru kararlı bir çözümün doğruluğudur ve $u_f$'ye bağlı değildir. Düşük duyarlık yalnızca hatanın ne kadar hızlı düştüğüne ve düşüp düşmediğine karar verir.

## Bir deney

`TestRefine` testi, $A = H_1 \Sigma H_2$ biçiminde 100 mertebesinde üç matris kurar. Burada $H_1$ ve $H_2$ iki rastgele Householder yansımasıdır, tekil değerler 1'den $10^{-2}$, $10^{-6}$ ve $10^{-10}$'a kadar logaritmik ölçekte eşit aralıklıdır. Böylece $\kappa_2(A) = 10^{2}$, $10^{6}$ ve $10^{10}$ olur. $u_f \kappa_2(A)$ ise yaklaşık $6 \cdot 10^{-6}$, $0.06$ ve 600'dür. $x$ çözümünün elemanları standart normaldir. @fig:luc-refinement, $\lVert x_k - x \rVert_\infty / \lVert x \rVert_\infty$ bağıl hatalarını gösterir.

- $\kappa = 10^{2}$ için hatalar 0, 1 ve 2 adımdan sonra $9.2 \cdot 10^{-7}$, $1.6 \cdot 10^{-12}$ ve $9.7 \cdot 10^{-16}$'dır, sonra $6 \cdot 10^{-16}$ ile $1.1 \cdot 10^{-15}$ arasında kalır.
- $\kappa = 10^{6}$ için hatalar $1.1 \cdot 10^{-3}$, $2.0 \cdot 10^{-7}$ ve $3.8 \cdot 10^{-11}$'dir, sonra $3 \cdot 10^{-12}$ ile $8 \cdot 10^{-12}$ arasında kalır.
- $\kappa = 10^{10}$ için hata 46'dan başlar, yani tek duyarlıklı çözümün doğru tek bir basamağı yoktur. On adımdan sonra hâlâ 3.6'dır.

İlk iki çalıştırmada her adım hatayı sırasıyla yaklaşık $2 \cdot 10^{-6}$ ve yaklaşık $2 \cdot 10^{-4}$ ile çarpar. İkisi de $u_f \kappa_2(A)$'dan küçüktür, teoremin sınırının izin verdiği gibi. Çift duyarlıkta kısmi pivotlamalı LU, aynı sistemlerde $1.7 \cdot 10^{-15}$ ve $6.7 \cdot 10^{-12}$ hatalarını verir. Demek ki iyileştirme, tek duyarlıkta bir ayrışım maliyetiyle çift duyarlığın doğruluğuna ulaşır. Üçüncü çalıştırmada $\eta < \frac{1}{2}$ varsayımı sağlanmaz ve teorem hiçbir şey vaat etmez. Orada çift duyarlıkta LU, $1.5 \cdot 10^{-7}$ hatası verir.

::: figure fig:luc-refinement {fig=c3-luc-refinement width=0.85}
LU tek duyarlıkta, artık çift duyarlıkta iken iyileştirmenin bağıl hatası, $k$ adımına göre. Matrislerin mertebesi 100'dür ve $\kappa_2 = 10^{2}$ (vurgulu), $10^{6}$ (siyah) ve $10^{10}$ (gri) değerlerindedir. Hatalar logaritmik ölçektedir. Kesikli çizgi, çift duyarlığın $u$ birim yuvarlamasıdır.
:::

$1/u_f$'yi aşan matrisler için düşük duyarlıklı çarpanların daha iyi bir kullanımı vardır. $L U$ ile bir çözüm yapmak yerine, düzeltme denklemi $L U$ ile ön koşullandırılmış GMRES ile çözülür. İyileştirme o zaman çok daha büyük $\kappa(A)$ için yakınsar. Carson ve Higham bunu üç duyarlıkla göstermiştir [@carsonhigham2018]. Bölüm 11, GMRES incelendikten sonra buna döner.

::: check chk:luc-refinement
1. @thm:luc-mixed-refinement içinde $\eta = \frac{1}{4}$, $\varphi = 10^{-15}$ ve $\psi = 10^{-16}$ için hatanın limiti nedir?
2. LU yarım duyarlıkta ise $u_f = 2^{-11} \approx 4.9 \cdot 10^{-4}$ olur. İyileştirmenin yaklaşık hangi $\kappa(A)$ değerine kadar yakınsaması beklenebilir?
3. İyileştirmenin limiti neden $u_f$'ye bağlı değildir?
:::
