---
title: "Özet"
source: content/N15-several-complex-variables/10-stein-manifolds/summary.md
source_hash: "effaab52"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Bir Stein manifoldu holomorf dışbükeydir ve fonksiyonları noktaları ayırır, koordinat verir (@def:stei-stein). Holomorfluk bölgeleri, $\mathbb{C}^N$'nin kapalı altmanifoldları ve çarpımlar örneklerdir (@prop:stei-examples). Pozitif boyutlu kompakt manifoldlar Stein değildir.
- Bir Stein manifoldu çokyüzlülerin birleşimidir ve bunların her biri bir kutunun yakınında kapalı bir altmanifolddur (@prop:stei-polyhedra).
- Pürüzsüz fonksiyonlar üzerindeki modül demetlerinin pozitif derecelerde kohomolojisi yoktur (@lem:stei-fine). Demek ki $\bar\partial$, $H^q(X, \Omega^p)$'yi hesaplar (@thm:stei-dolbeault). Sözde dışbükey açık kümeler üzerinde $q \ge 1$ için $H^q(\Omega, \mathcal{O}) = 0$'dır (@cor:stei-vanishing).
- $K' \cap K''$ yakınında tersinir bir holomorf matris bir $c'c''$ çarpımıdır (@lem:stei-cartan). İspat bir toplamı ayırır ve adımı yineler; hatanın her seferinde karesi alınır.
- Bir Stein manifoldu üzerinde her koherent demet için $q \ge 1$ iken $H^q = 0$'dır ve global kesitleri sapları üretir (@thm:stei-b). Bu önce kutuların yakınında ispatlanır (@thm:stei-box).
- Fonksiyonlar analitik kümelerden genişler (@cor:stei-extension) ve fonksiyonların ortak sıfırı yoksa $1$ onların bir bileşimidir (@cor:stei-division). Uygun kompakt kümelerin yakınında katsayılar vardır (@cor:stei-compact).
- Doğru demetlerini $H^2(X, \mathbb{Z})$ sınıflandırır (@thm:stei-picard). Demek ki ikinci Cousin probleminin yalnızca topolojik bir engeli vardır.
- $q > \dim X$ için $H^q(X, \mathbb{C}) = 0$'dır (@cor:stei-topology). Bütün koherent idealler için $H^1(X, \mathcal{I}) = 0$ ise $X$ Stein'dır (@thm:stei-serre).
- İspatsız ifade edilenler: @thm:stei-embedding, @thm:stei-grauert, @thm:stei-surfaces ve @thm:stei-bundles.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\mathcal{E}^{p, q}$ | $(p, q)$ türünden pürüzsüz formların demeti | @sec:stei-manifolds |
| $\Omega^p$ | $p$ dereceli holomorf formların demeti | @sec:stei-manifolds |
| $\hat K_X$ | bir $X$ karmaşık manifoldundaki kompakt bir $K$ kümesinin holomorf dışbükey örtüsü | @sec:stei-stein |
| $Q$ | $\mathbb{C}$'deki $\lvert\operatorname{Re}\zeta\rvert \le 1$, $\lvert\operatorname{Im}\zeta\rvert \le 1$ kapalı karesi | @sec:stei-stein |
| $P_\nu$, $K_\nu$ | bir Stein manifoldunu tüketen açık ve kompakt çokyüzlüler | @sec:stei-stein |
| $H^{p, q}(X)$ | $X$'in Dolbeault kohomolojisi: $(p, q)$ türünden $\bar\partial$-kapalı formların tam olanlara göre bölüm uzayı | @sec:stei-dolbeault |
| $N_r(K)$ | kapalı bir $K$ kutusunun çevresinde, kenarları iki yönde de $r$ kadar daha uzun olan açık kutu | @sec:stei-matrices |
| $H^q(K, \mathcal{F})$ | $H^q(U, \mathcal{F})$ gruplarının açık $U \supseteq K$ kümeleri üzerinden kolimiti | @sec:stei-box |
| $\lvert s\rvert_\nu$ | $K_\nu$ yakınındaki bir $s$ kesitinin, sabit üreteçlere göre katsayılarıyla ölçülen büyüklüğü | @sec:stei-theorem-b |
| $\mathcal{O}^\ast$ | sıfırı olmayan holomorf fonksiyonların demeti | @sec:stei-consequences |
