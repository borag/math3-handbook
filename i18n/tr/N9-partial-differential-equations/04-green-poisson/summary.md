---
title: "Özet"
source: content/N9-partial-differential-equations/04-green-poisson/summary.md
source_hash: "4a8cf3d4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $\Phi$ fonksiyonu bir $1$ nokta yükünün potansiyelidir ve $\nabla\Phi$'nin, yükün çevresindeki her küreden geçen akısı $-1$'dir (@def:pgn-phi, @ex:pgn-flux).
- $C^1$ sınıfından olan ve bir yuvarın dışında sıfır olan $f$ için Newton potansiyeli $C^2$ sınıfındandır ve $-\Delta u = f$ denklemini çözer (@thm:pgn-newtonian).
- Pürüzsüz bir fonksiyonu, $U$'daki Laplasyeni ile $\partial U$ üzerindeki değerleri ve normal türevleri belirler (@thm:pgn-representation). Green fonksiyonuyla normal türevler gerekmez (@def:pgn-green, @eq:pgn-green-solution).
- Green fonksiyonu biriciktir ve negatif değildir. $U$ bağlantılıysa pozitiftir; pürüzsüz bir sınıra kadar pürüzsüzse simetriktir (@prop:pgn-symmetry).
- Görüntü yükleri yarı uzayın, çeyrek düzlemin ve yuvarın Green fonksiyonunu verir (@prop:pgn-half-space, @ex:pgn-quarter-plane, @eq:pgn-ball-green).
- Poisson integrali, bir yuvarda Dirichlet problemini her sürekli sınır fonksiyonu için çözer (@thm:pgn-poisson-ball). Çözüm biriciktir ve verilere sürekli olarak bağlıdır (@thm:pgn-dirichlet-ball).
- Formül, en iyi sabitlerle Harnack eşitsizliğini (@prop:pgn-harnack) ve yansıma ilkesini (@prop:pgn-reflection) verir. Kelvin dönüşümü bir kürenin içi ile dışının yerlerini değiştirir (@prop:pgn-kelvin).
- Verilerin altında kalan bütün alt harmonik fonksiyonların supremumu harmoniktir (@thm:pgn-perron). Bir engel, bir sınır noktasını düzenli yapar (@lem:pgn-barrier).
- Dirichlet probleminin bütün sürekli veriler için bir çözümü ancak ve ancak bütün sınır noktaları düzenliyse vardır. Her sınır noktasında bir dış yuvar yeterlidir (@thm:pgn-regular).
- Yalıtılmış bir sınır noktası ve ince bir dikenin ucu düzenli değildir (@ex:pgn-punctured-ball, @ex:pgn-spine). $n \ge 3$ için Wiener ölçütü bütün durumlarda karar verir (@rem:pgn-wiener).
- Bir bölgenin dışındaki yükler kesin olarak harmonik bir fonksiyon verir ve sınırdaki hata içerideki hatayı sınırlar (@alg:pgn-charges, @eq:pgn-error-bound).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\Phi$ | orijindeki bir 1 nokta yükünün potansiyeli | @sec:pgn-opening |
| $G(x, y)$ | bir bölgenin, kutbu $x$ olan Green fonksiyonu | @sec:pgn-representation |
| $h_x$ | sınırdaki değerleri potansiyelin değerleri olan harmonik fonksiyon | @sec:pgn-representation |
| $\mathbb{R}^n_+$ | son koordinatı pozitif olan noktalar | @sec:pgn-half-space |
| $x^*$ | $x$'in, son koordinatın 0 olduğu düzleme göre ayna görüntüsü | @sec:pgn-half-space |
| $P(x, y)$ | yarı uzayın Poisson çekirdeği | @sec:pgn-half-space |
| $\tilde x$ | $x$'in bir küreye göre görüntü noktası | @sec:pgn-ball |
| $K(x, y)$ | bir yuvarın Poisson çekirdeği | @sec:pgn-ball |
| $\mathcal{K}u$ | $u$'nun Kelvin dönüşümü | @sec:pgn-consequences |
| $S_g$ | sınırda en çok $g$ olan alt harmonik fonksiyonlar | @sec:pgn-perron |
| $u_g$ | $g$ verisi için Perron çözümü | @sec:pgn-perron |
| $\operatorname{cap}(E)$ | kompakt bir $E$ kümesinin kapasitesi | @sec:pgn-irregular |
