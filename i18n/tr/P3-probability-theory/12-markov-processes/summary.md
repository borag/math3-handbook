---
title: Özet
source: content/P3-probability-theory/12-markov-processes/summary.md
source_hash: "ae06f7fa"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Bir Markov çekirdeği her $x$ durumu için bir $P(x, \cdot)$ dağılımı verir. Çekirdekler fonksiyonlara ve dağılımlara etki eder ve bileşke oluşturur (@def:mkv-kernel, @prop:mkv-kernel-compose).
- Bir başlangıç dağılımı ve bir çekirdek, zincirin yollar üzerindeki dağılımını tanımlar (@thm:mkv-ionescu-tulcea). $\mathcal{F}_n$ verildiğinde, $n$ zamanından sonraki yol $\mathbb{P}_{X_n}$ dağılımına sahiptir (@eq:mkv-simple-markov). Aynısı durma zamanlarında da geçerlidir (@thm:mkv-strong-markov).
- $f(X_n)$ ile sürüklenmelerinin toplamı $(Pf - f)(X_k)$ arasındaki fark bir martingaldir ve harmonik fonksiyonlar ulaşma olasılıklarını verir (@prop:mkv-chain-martingale, @prop:mkv-harmonic-hitting).
- Üstel boşluklar, bağımsız Poisson artışları olan bir Poisson süreci verir (@thm:mkv-poisson-increments). $N_t = n$ verildiğinde varışlar, sıralanmış düzgün noktalardır (@prop:mkv-order-statistics).
- Seyreltme bağımsız Poisson süreçleri verir ve birleştirme oranları toplar (@thm:mkv-thinning, @prop:mkv-superposition). Sabit bir zamanı kapsayan boşluk, uzun boşluklara doğru yanlıdır (@prop:mkv-inspection).
- Bir Q-matrisi, bir sıçrama zinciri ve üstel kalma süreleri aracılığıyla sürekli zamanlı bir zinciri tanımlar (@def:mkv-continuous-chain). Sonlu bir küme üzerinde $P(t) = e^{tQ}$ olur ve ileri ile geri denklemler geçerlidir (@thm:mkv-matrix-exponential, @prop:mkv-forward-backward).
- Bir dağılım, bir doğum-ölüm zinciri için ancak ve ancak ayrıntılı dengeyi sağlıyorsa durağandır (@prop:mkv-birth-death-stationary). $\rho < 1$ olan M/M/1 kuyruğu $(1 - \rho) \rho^k$ dağılımına sahiptir (@thm:mkv-mm1) ve Little yasası $W = 1 / (\mu - \lambda)$ verir (@prop:mkv-little).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $P(x, A)$ | bir Markov çekirdeği, $x$'ten $A$'ya gitme olasılığı | @sec:mkv-kernels |
| $Pf$ | $x \mapsto \int f(y) \, P(x, dy)$ fonksiyonu | @sec:mkv-kernels |
| $\mu P$ | $B \mapsto \int P(x, B) \, \mu(dx)$ dağılımı | @sec:mkv-kernels |
| $PQ$ | iki çekirdeğin bileşkesi | @sec:mkv-kernels |
| $\mathcal{N}(ax, 1)$ | AR(1) zincirinin çekirdeği | @sec:mkv-kernels |
| $\mathbb{P}_\mu$ | $\mu$ başlangıç dağılımına sahip kanonik zincirin dağılımı | @sec:mkv-canonical |
| $\mathbb{P}_x$ | $x$'ten başlayan kanonik zincirin dağılımı | @sec:mkv-canonical |
| $\mathbb{E}_x$ | $\mathbb{P}_x$ altındaki beklenen değer | @sec:mkv-canonical |
| $\theta_n$ | bir yolun $n$ adım kaydırılması | @sec:mkv-canonical |
| $\mathcal{F}_\tau$ | bir $\tau$ durma zamanından önceki olayların σ-cebiri | @sec:mkv-strong-markov |
| $T_y$, $H_A$ | $0$ zamanından sonra $y$'ye ilk uğrama ve $A$'da bulunulan ilk zaman | @sec:mkv-strong-markov |
| $N_t$, $T_n$, $G_n$ | bir Poisson sürecinin sayımı, varış zamanları ve boşlukları | @sec:mkv-poisson |
| $\lambda$ | bir Poisson sürecinin oranı ya da bir kuyruğun varış oranı | @sec:mkv-poisson |
| $A_t$ | $t$ zamanındaki yaş | @sec:mkv-poisson-operations |
| $R_t$ | $t$ zamanındaki kalan süre | @sec:mkv-poisson-operations |
| $L_t$ | $t$'yi kapsayan boşluk | @sec:mkv-poisson-operations |
| $Q$ | bir Q-matrisi | @sec:mkv-continuous-time |
| $q(x, y)$, $q(x)$ | $x$'ten $y$'ye sıçrama oranı ve $x$'ten çıkış oranı | @sec:mkv-continuous-time |
| $\Pi$, $Y_n$, $S_n$, $J_n$ | sıçrama matrisi, sıçrama zinciri, kalma süreleri ve sıçrama zamanları | @sec:mkv-continuous-time |
| $e^{tQ}$ | sürekli zamanlı bir zincirin $P(t)$ geçiş matrisi | @sec:mkv-continuous-time |
| $\pi$ | bir durağan dağılım | @sec:mkv-kernels |
| $\Pi_\infty$ | satırları bir $\pi$ durağan dağılımına eşit olan matris | @sec:mkv-continuous-time |
| $\lambda_k$, $\mu_k$ | doğum ve ölüm oranları | @sec:mkv-continuous-time |
| $\mu$, $\rho$ | bir kuyruğun hizmet oranı ve $\lambda / \mu$ yükü | @sec:mkv-queue |
| $L$, $W$ | sistemdeki ortalama sayı ve sistemde geçen ortalama süre | @sec:mkv-queue |
