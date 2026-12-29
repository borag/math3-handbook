---
title: Özet
source: content/N23-special-functions-asymptotics-approximation/12-best-uniform-approximation/summary.md
source_hash: "67dde36e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Boyutu $n$ olan bir $V \subseteq C(K)$ doğrusal uzayı, içindeki her $v \ne 0$'ın en çok $n - 1$ sıfırı varsa bir Haar uzayıdır. Her $f \in C(K)$'nin bir ve yalnız bir en iyi yaklaşımının olması, ancak ve ancak bu uzaylar için geçerlidir (@thm:chba-haar). Polinomlar, bir çember üzerindeki trigonometrik polinomlar ve üstel fonksiyonların toplamları örneklerdir.
- $p$ ancak ve ancak hiçbir $q \in V$, $|f - p|$'nin en büyük olduğu bütün noktalarda $f - p$ ile aynı işaretli değilse bir en iyi yaklaşımdır (@thm:chba-kolmogorov). Bunu ispatlamak için bu noktaların en çok $n + 1$ tanesi ve pozitif $\lambda_i$ sayıları yeter (@prop:chba-certificate).
- Bir aralık ya da bir çember üzerindeki bir Haar uzayı için $p$ ancak ve ancak $f - p$, $n + 1$ noktada dönüşümlü işaretlerle $\pm \lVert f - p \rVert$ değerlerini alıyorsa en iyisidir (@thm:chba-alternation). $\mathcal{P}_n$ için bunlar $n + 2$ noktadır. İşaretleri dönüşümlü olan her hata, uzaklık için bir alt sınır verir (@prop:chba-lower-bound).
- $f$'ye bağlı bir $\gamma > 0$ ile $\lVert f - q \rVert \ge \lVert f - p \rVert + \gamma \lVert p - q \rVert$'dir (@thm:chba-strong). Demek ki $P$ dönüşümü süreklidir (@cor:chba-freud), ama doğrusal değildir (@pit:chba-nonlinear).
- Değişim yöntemi problemi $n + 1$ nokta üzerinde çözer ve hatası en büyük olan noktayı içeri alır. Her adımda $|h| \le \operatorname{dist}(f, V) \le M$'dir. En az geometrik bir seri kadar hızlı yakınsar (@thm:chba-exchange).
- $T_n$'nin $n + 1$ ekstrem noktasında $|p| \le 1$ ise $|x| \ge 1$ için $|p^{(k)}(x)| \le |T_n^{(k)}(x)|$'tir (@thm:chba-growth). $a > 1$ için $\frac{1}{x - a}$'nın $\mathcal{P}_n$'ye uzaklığı $\frac{(a - \sqrt{a^2 - 1})^n}{a^2 - 1}$'dir (@prop:chba-pole).
- Uzaklık, $V$ üzerinde 0 veren ve $\sum |c_i| = 1$ olan ağırlıklar üzerinden $\sum c_i f(x_i)$'nin en büyük değeridir (@thm:chba-duality).
- Ortalama anlamında $p$, her $q \in V$ için $\int q \operatorname{sgn}(f - p) \, dx = 0$ ise en iyisidir (@thm:chba-mean). Polinomlar için, hatanın başka işaret değişimi yoksa, $U_{n+1}$'in sıfırlarında interpolasyon yapılır (@cor:chba-canonical).
- $(n, n)$ tipinden bir rasyonel fonksiyon, $n \ge 5$ için $[-1, 1]$ üzerinde $|x|$'e en çok $3 e^{-\sqrt n}$ hatayla yaklaşır (@thm:chba-newman). En iyi hata yaklaşık $8 e^{-\pi \sqrt n}$'dir, polinomlar için ise yaklaşık $\frac{0.28}{n}$'dir.
- $T_n$'nin ekstrem noktalarında interpolasyonun hatası, en iyi polinomun hatasının yalnızca küçük bir katıdır (@eq:chba-near-best).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $K$, $C(K)$ | kompakt bir metrik uzay ve onun üzerindeki sürekli gerçek fonksiyonlar, maksimum normuyla | @sec:chba-haar |
| $V$, $n$ | bir doğrusal fonksiyon uzayı ve boyutu | @sec:chba-haar |
| $\operatorname{dist}(f, V)$ | $f$'nin $V$'ye uzaklığı | @sec:chba-haar |
| $\mathcal{P}_n$ | derecesi en çok $n$ olan gerçek polinomlar | @sec:chba-opening |
| $E_n(f)$ | $f$'nin $[-1, 1]$ üzerinde $\mathcal{P}_n$'ye uzaklığı | @sec:chba-opening |
| $Pf$ | $f$'ye bir Haar uzayında en iyi yaklaşım | @sec:chba-strong |
| $c_i$ | $x_i$ noktalarında, her $v \in V$ için $\sum c_i v(x_i) = 0$ olan ağırlıklar | @sec:chba-alternation |
| $\gamma$ | güçlü teklikteki sayı | @sec:chba-strong |
| $h$, $\lvert h \rvert$ | değişim yönteminin noktalarındaki seviyelenmiş hata ve seviyesi | @sec:chba-exchange |
| $M$ | o anki yaklaşımın en büyük hatası | @sec:chba-exchange |
| $T_n$, $U_n$ | birinci ve ikinci tür Chebyshev polinomları | @sec:chba-growth |
| $\rho$ | $a > 1$'deki bir kutup için $a - \sqrt{a^2 - 1}$ | @sec:chba-growth |
| $(m, n)$ | bir rasyonel fonksiyonun tipi, önce pay | @sec:chba-rational |
| $\xi$ | $e^{-1/\sqrt n}$, Newman fonksiyonundaki noktaların oranı | @sec:chba-rational |
| $\Lambda$ | bir interpolasyon dönüşümünün normu | @sec:chba-computing |
