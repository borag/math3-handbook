---
title: Özet
source: content/T4-elliptic-curves/03-torsion/summary.md
source_hash: "78b3a998"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Burulma noktası, sonlu mertebeli bir noktadır. Mertebesi 2 olan noktalarda $y = 0$ olur (@prop:tors-order-two), mertebesi 3 olan noktalar ise bükümlerdir, yani $\psi_3$'ün kökleridir (@prop:tors-order-three-flex).
- Bölme polinomları $\psi_n$ bir özyineleme ile kurulur (@def:tors-division-polynomial, @alg:tors-division). Karakteristik 0'da bu polinomlar $E[n] \setminus \{O\}$ üzerinde ve yalnızca orada sıfır olur ve $x(nP) = \phi_n/\psi_n^2$ eşitliği geçerlidir (@prop:tors-division-recursion). $\mathbb{C}$ üzerinde $E[n] \cong (\mathbb{Z}/n\mathbb{Z})^2$ olur.
- Tam sayı katsayılı $y^2 = x^3 + ax + b$ eğrisinde sonlu mertebeli bir noktanın koordinatları tam sayıdır ve $y = 0$ ya da $y^2 \mid 4a^3 + 27b^2$ olur (@thm:tors-nagell-lutz). Bu, sonlu bir aday listesi verir (@alg:tors-nagell-lutz). $y^2 = x^3 + 1$ eğrisinin burulma alt grubu $\mathbb{Z}/6\mathbb{Z}$'dir (@prop:tors-x3-plus-1).
- İspatta, $x$ değeri için $v_p(x) \leq -2k$ olan noktaların oluşturduğu $E(p^k)$ alt grupları kullanılır. $t = x/y$ koordinatında toplama, $p^{5k}$ modülünde toplamadır ve 2 dâhil her $p$ asalı için $E(p)$'nin $O$'dan başka burulma noktası yoktur (@thm:tors-filtration).
- $p \nmid 2(4a^3 + 27b^2)$ olan bir $p$ asalı için mod $p$ indirgeme, çekirdeği $E(p)$ olan bir homomorfizmadır ve burulma alt grubu üzerinde bire birdir. Bu yüzden burulma alt grubunun mertebesi her $\#\tilde{E}(\mathbb{F}_p)$ sayısını böler (@thm:tors-reduction-injective, @alg:tors-reduce). Tam sayı katsayılı denklemlerinden biri için $p \nmid \Delta$ ise eğrinin $p$ asalında iyi indirgemesi vardır (@def:tors-good-reduction).
- Tam sayı koordinatlı noktaların sonlu mertebeli olması gerekmez: $y^2 = x^3 + 17$ eğrisinin on altı tam sayı koordinatlı noktası vardır ve burulma alt grubu aşikârdır. Siegel teoremine göre tam sayı koordinatlı noktaların sayısı sonludur (@thm:tors-siegel).
- Mazur teoremi, $\mathbb{Q}$ üzerinde olası on beş burulma grubunu listeler (@thm:tors-mazur). Tate normal biçimi her biri için bir eğri verir (@prop:tors-tate-normal-form).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $E(\mathbb{Q})_{\mathrm{tors}}$ | $E(\mathbb{Q})$'nun burulma alt grubu, yani sonlu mertebeli noktaları | @sec:tors-points |
| $E[n]$ | bir eliptik eğrinin $n$-burulma alt grubu, yani $nP = O$ olan $P$ noktaları | @sec:tors-points |
| $\psi_n$ | $O$ dışındaki $E[n]$ noktalarında sıfır olan $\psi_n$ bölme polinomu | @sec:tors-division |
| $\phi_n$ | $x\psi_n^2 - \psi_{n+1}\psi_{n-1}$ polinomu, $x(nP)$'nin payı | @sec:tors-division |
| $\tilde{E}$ | tam sayı katsayılı bir eğrinin mod $p$ indirgemesi, $\mathbb{F}_p$ üzerinde bir eğri | @sec:tors-reduction |
| $\tilde{P}$ | $E(\mathbb{Q})$'nun bir noktasının mod $p$ indirgemesi, indirgenmiş eğrinin bir noktası | @sec:tors-reduction |
