---
title: Özet
source: content/P1-probability/12-markov/summary.md
source_hash: "40829970"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Geçiş matrisi $P$ olan bir Markov zinciri, sayılabilir bir $S$ kümesinde, geçmişin tamamı verildiğinde bir sonraki durumun dağılımı $P(X_n, \cdot)$ olan rastgele bir $X_0, X_1, \dots$ dizisidir (@def:markov-chain). Bir yolun olasılığı, başlangıç olasılığı ile yol boyunca geçiş olasılıklarının çarpımıdır (@prop:markov-path).
- $n$ adımlı olasılıklar, uzunluğu $n$ olan yürüyüşler üzerinden alınan toplamlardır ve $P^{m+n}(i, j) = \sum_k P^m(i, k) P^n(k, j)$ Chapman-Kolmogorov denklemlerini sağlar (@thm:chapman-kolmogorov). $n$ anındaki dağılım $\mathbb{P}(X_n = j) = \sum_i \mu(i) P^n(i, j)$ ile verilir.
- Birbirine ulaşabilen durumlar haberleşen sınıfları oluşturur (@def:communicating-class). Tek sınıfı olan zincir indirgenemezdir (@def:irreducible-chain). Bir durumun periyodu, dönüş zamanlarının en büyük ortak bölenidir ve bir sınıfın bütün durumları için aynıdır (@def:period, @prop:markov-period-class). Sonlu, indirgenemez ve aperiyodik bir zincirde, bütün $i, j$ ve bütün büyük $n$ için $P^n(i, j) > 0$ olur (@prop:markov-positive-power).
- Ulaşma olasılıkları ve ortalama ulaşma zamanları birinci adım denklemlerini çözer ve ulaşma olasılıkları bu denklemlerin negatif olmayan en küçük çözümüdür (@thm:first-step-analysis). $\rho = \frac{q}{p} \ne 1$ olan kumarbazın iflası probleminde, $i$ durumundan başlayan iflas olasılığı $\frac{\rho^i - \rho^N}{1 - \rho^N}$ değerindedir (@prop:gamblers-ruin).
- Zincir bir duruma 1 olasılıkla geri dönüyorsa o duruma kalıcı durum denir ve bu, tam olarak $\sum_n P^n(i, i) = \infty$ olduğunda gerçekleşir (@thm:recurrence-criterion). Kalıcılık bir sınıfın özelliğidir. $\mathbb{Z}^d$ üzerindeki basit rastgele yürüyüş $d \le 2$ için kalıcı, $d \ge 3$ için geçicidir (@thm:polya-recurrence).
- Bir durağan dağılım $\pi$, her $j$ için $\sum_i \pi(i) P(i, j) = \pi(j)$ eşitliğini sağlar (@def:stationary-distribution). Sonlu ve indirgenemez bir zincirin tam olarak bir tane durağan dağılımı vardır ve $\pi(i) = \frac{1}{\mathbb{E}_i[T_i]}$ olur, yani ortalama dönüş zamanının çarpmaya göre tersidir (@thm:stationary-exists-unique).
- Sonlu, indirgenemez ve aperiyodik bir zincir için, her başlangıç dağılımı $\mu$ ve $\alpha < 1$ olmak üzere $d_{TV}(\mu P^n, \pi) \le C \alpha^n$ olur (@thm:markov-convergence). İspat, zincirin iki kopyasını karşılaşana kadar yürütür ve bağlaşım eşitsizliği uzaklığı, henüz karşılaşmamış olma olasılığıyla sınırlar (@lem:coupling-inequality).
- Ergodik teorem: sonlu ve indirgenemez bir zincirin ilk $n$ adımının $i$ durumunda geçirdiği zamanın oranı, periyodik bir zincir için de, 1 olasılıkla $\pi(i)$ değerine yakınsar (@thm:markov-ergodic). Bütün $i, j$ için $\pi(i) P(i, j) = \pi(j) P(j, i)$ ise $\pi$ durağandır ve zincir tersinirdir (@prop:detailed-balance-stationary). Bağlantılı bir çizge üzerindeki rastgele yürüyüşte $\pi(v) = \frac{\deg v}{2|E|}$ olur ve PageRank, sönümleme katsayısı $0.85$ olan rastgele bir gezginin durağan dağılımıdır.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $P(i, j)$ | bir Markov zincirinin geçiş olasılığı $P(i, j)$, $i$ durumundan $j$ durumuna bir adım olasılığı | @sec:markov-property |
| $P^n(i, j)$ | $n$ adımlı geçiş olasılığı $P^n(i, j)$, $i$ durumundan başlayıp $n$ adım sonra $j$ durumunda olma olasılığı | @sec:markov-n-step |
| $\pi$ | bir Markov zincirinin durağan dağılımı, durumlar üzerinde $\sum_i \pi(i) P(i, j) = \pi(j)$ eşitliğini sağlayan bir dağılım | @sec:markov-stationary |
| $d_{TV}(\mu, \nu)$ | iki dağılım arasındaki toplam varyasyon uzaklığı, bir olayın olasılıklarının en büyük farkı | @sec:markov-convergence |
