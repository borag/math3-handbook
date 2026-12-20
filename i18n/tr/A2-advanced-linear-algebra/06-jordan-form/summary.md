---
title: Özet
source: content/A2-advanced-linear-algebra/06-jordan-form/summary.md
source_hash: "4e0c51aa"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- $\lambda$ için bir genelleştirilmiş özvektör, $T - \lambda$ operatörünün bir kuvvetiyle sıfırlanır. $(T - \lambda)^k$ operatörlerinin çekirdekleri $k$ ile birlikte büyür ve $k = n$ değerinde ya da daha önce durur. Bu yüzden genelleştirilmiş özuzay $G_\lambda = \ker (T - \lambda)^n$ olur (@lem:jor-kernel-chain). Bu uzay $T$ altında değişmezdir ve $T$'nin bu uzaydaki tek özdeğeri $\lambda$'dır (@prop:jor-generalized-invariant).
- $\chi_T$ parçalanırsa $V$, genelleştirilmiş özuzayların direkt toplamıdır ve $\dim G_\lambda$, $\lambda$'nın cebirsel katlılığıdır (@thm:jor-decomposition). Bu, Bölüm 5'teki birincil ayrışımın doğrusal çarpanlarla yazılmış hâlidir.
- Bir nilpotent operatörün $N^{k-1} v, \dots, Nv, v$ biçiminde zincirlerden oluşan bir tabanı vardır (@thm:jor-nilpotent-structure). Nokta diyagramında $k$. satırda $r_{k-1} - r_k$ nokta bulunur ve burada $r_k = \operatorname{rank} N^k$ olur (@prop:jor-dot-rows). Yani kuvvetlerin rankları zincirlerin uzunluklarını belirler.
- Karakteristik polinomu parçalanan her operatörün bir Jordan tabanı vardır. Bu tabanda operatörün matrisi, $J_k(\lambda) = \lambda I + N_k$ biçimindeki Jordan bloklarının toplamıdır (@thm:jor-existence). $\lambda$ için blok sayısı onun geometrik katlılığıdır ve en büyük bloğun boyutu, $m_T$ içinde $x - \lambda$ çarpanının üssüdür.
- Jordan biçimi blokların sırası farkıyla tektir: $J_k(\lambda)$ bloklarının sayısı $r_{k-1} - 2r_k + r_{k+1}$ olur ve burada $r_k = \operatorname{rank}(T - \lambda)^k$ alınır (@thm:jor-uniqueness). Karakteristik polinomları parçalanan iki matris, ancak ve ancak bu ranklar eşitse benzerdir (@thm:jor-similarity).
- Jordan biçimi sürekli değildir: $N_n + \varepsilon E$ matrisinin büyüklüğü $|\varepsilon|^{1/n}$ olan $n$ farklı özdeğeri vardır (@prop:jor-perturbation). Bu yüzden programlar Jordan biçimini kesin aritmetikle hesaplar, sayısal çalışmalarda ise Schur biçimi kullanılır.
- Bir bloğun kuvvetlerinin ve üstellerinin kapalı biçimleri vardır: $J_k(\lambda)^m$ matrisinin elemanları $\binom{m}{j} \lambda^{m-j}$, $e^{t J_k(\lambda)}$ matrisinin elemanları ise $t^j e^{\lambda t}/j!$ olur (@prop:jor-power, @thm:jor-exp-block). $x' = Ax$ sistemi, her $A$ için, ancak ve ancak her özdeğerin gerçek kısmı negatifse kararlıdır (@cor:jor-stability).
- Bir gerçek matrisin gerçek Jordan biçimi vardır. Bu biçimde gerçek özdeğerler için $J_k(\lambda)$ blokları, her $a \pm bi$ çifti için $C_k(a, b)$ blokları bulunur (@thm:jor-real).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $G_\lambda(T)$ | $T$'nin $\lambda$ özdeğeri için genelleştirilmiş özuzayı | @sec:jor-generalized |
| $J_k(\lambda)$ | $\lambda$ özdeğerli, $k$ boyutlu Jordan bloğu | @sec:jor-existence |
| $C_k(a, b)$ | $a \pm bi$ çifti için köşegeninde $k$ blok bulunan gerçek Jordan bloğu | @sec:jor-functions |
