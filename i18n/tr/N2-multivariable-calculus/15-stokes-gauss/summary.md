---
title: Özet
source: content/N2-multivariable-calculus/15-stokes-gauss/summary.md
source_hash: "a4e94b3d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- $\mathbf{F} = (P, Q, R)$ alanının rotasyoneli $(R_y - Q_z, \ P_z - R_x, \ Q_x - P_y)$, diverjansı ise $P_x + Q_y + R_z$'dir (@def:curl, @def:divergence). $\nabla = (\partial_x, \partial_y, \partial_z)$ ile bunlar $\nabla \times \mathbf{F}$ ve $\nabla \cdot \mathbf{F}$ olarak yazılır. Açısal hızı $\boldsymbol{\omega}$ olan bir dönmenin rotasyoneli $2\boldsymbol{\omega}$'dır ve $\mathbf{x}$ alanının diverjansı 3'tür.
- Rotasyonelin $\mathbf{n}$ yönündeki bileşeni, $\mathbf{n}$'ye ortogonal küçük disklerin çevresindeki birim alan başına dolaşımdır. Diverjans ise küçük küplerden dışarı çıkan birim hacim başına akıdır (@eq:sg-curl-limit, @eq:sg-div-limit).
- Bir yama için Stokes teoremi: $\oint_{\partial S} \mathbf{F} \cdot d\mathbf{r} = \iint_S \operatorname{curl} \mathbf{F} \cdot d\mathbf{S}$. Burada kenar, dikdörtgenin sınırının görüntüsüdür (@thm:stokes-patch). İspat, eğrisel integrali dikdörtgene geri çeker ve Green teoremini uygular.
- Yönlendirilmiş bir yüzeyin kenarı indüklenmiş yönlendirmeyi alır: başınız $\mathbf{n}$ yönündeyken yüzey solunuzda kalacak biçimde kenar boyunca yürürsünüz (@def:sg-induced-orientation). Stokes teoremi yamalardan oluşan yüzeyler için de geçerlidir, çünkü iç kenarlar birbirini götürür (@thm:stokes-surface). Kenarı aynı olan yüzeylerden bir rotasyonelin akısı aynıdır ve bir rotasyonelin kapalı bir yüzeyden dışarı akısı 0'dır.
- Bir kutu için Gauss teoremi, analizin temel teoreminden ve Fubini teoreminden çıkar (@thm:gauss-box). Aynı ispat, üç yönün her birinde iki grafik arasında kalan bölgeler olan temel cisimler için de geçerlidir (@thm:gauss-elementary).
- $\iint_{\partial E} \mathbf{F} \cdot \mathbf{n} \, dS = \iiint_E \operatorname{div} \mathbf{F} \, dV$ diverjans teoremi, sınırı dış normalli yamalardan oluşan cisimler için ve bütün cisim üzerinde $C^1$ sınıfından alanlar için geçerlidir (@thm:gauss-general). Ters kare alanı gibi içinde tekil bir noktası olan bir alanın, diverjansın görmediği bir akısı olabilir.
- Gauss yasası: elektrik alanının kapalı bir yüzeyden dışarı akısı, içindeki yükün $4\pi$ katıdır (@prop:sg-gauss-law). Yerel biçimi $\operatorname{div} \mathbf{E} = 4\pi\rho$ olarak yazılır. Kütlenin korunumu $\rho_t + \operatorname{div}(\rho \mathbf{u}) = 0$ süreklilik denklemini, ısının akışı ise $\kappa T_t = k \Delta T$ ısı denklemini verir (@eq:sg-continuity, @eq:sg-heat).
- Bir gradyanın rotasyoneli $\mathbf{0}$'dır ve bir rotasyonelin diverjansı 0'dır (@prop:curl-grad-zero, @prop:div-curl-zero). Bir kutu üzerinde rotasyoneli $\mathbf{0}$ olan her alan bir gradyandır ve diverjansı 0 olan her alan bir rotasyoneldir (@thm:poincare-lemma, @prop:sg-vector-potential). Delikli kümelerde bu bozulur; açı alanı ve ters kare alanı bunu gösterir.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\operatorname{curl} \mathbf{F}$ | uzaydaki bir vektör alanının rotasyoneli, $(R_y - Q_z, P_z - R_x, Q_x - P_y)$ | @sec:sg-curl-div |
| $\nabla \times \mathbf{F}$ | uzaydaki bir $\mathbf{F}$ vektör alanının rotasyoneli, nabla operatörüyle yazılmış | @sec:sg-curl-div |
| $\nabla \cdot \mathbf{F}$ | bir $\mathbf{F}$ vektör alanının diverjansı, nabla operatörüyle yazılmış | @sec:sg-curl-div |
