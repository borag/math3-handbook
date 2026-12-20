---
title: Özet
source: content/G2-classical-geometry/04-wallpaper-groups/summary.md
source_hash: "4c3aff18"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Ayrık bir izometri grubunda her noktanın her dairedeki görüntüleri sonlu sayıdadır (@def:wpg-discrete). Grubun ötelemeleri, $\Lambda$ vektörleriyle birlikte normal bir $T$ alt grubu oluşturur ve $G/T$, doğrusal kısımların nokta grubu $G_0$'dır (@def:wpg-translation-subgroup, @def:wpg-point-group, @prop:wpg-exact-sequence). Nokta grubu $\Lambda$'yı kendi üzerine eşler (@prop:wpg-point-group-acts) ve $\Lambda$ ya $\{0\}$, ya devirli bir grup ya da bir düzlem kafesidir (@lem:wpg-discrete-translations).
- Bir friz grubunun ötelemeleri tek doğrultudadır ve bunlardan yedi tane vardır (@def:wpg-frieze-group, @thm:wpg-seven-friezes).
- Her düzlem kafesinin, en kısa vektörlerini veren bir indirgenmiş tabanı vardır (@def:wpg-lattice, @def:wpg-reduced-basis, @prop:wpg-reduced-basis). Beş kafes tipi vardır (@thm:wpg-five-lattices, @def:wpg-lattice-type). Bir kafesi koruyan dönmenin mertebesi $1$, $2$, $3$, $4$ ya da $6$'dır (@thm:wpg-crystallographic).
- Bir duvar kâğıdı grubunun ötelemeleri iki doğrultudadır (@def:wpg-wallpaper-group). Nokta grubu on gruptan biridir ve kafesin tipini belirler (@thm:wpg-ten-point-groups). Bir simorfik grup, $T \rtimes G_0$ yarı direkt çarpımıdır (@def:wpg-symmorphic, @prop:wpg-symmorphic-split).
- Afin denklik farkıyla tam olarak on yedi duvar kâğıdı grubu vardır (@lem:wpg-reflection-lattice, @thm:wpg-seventeen). Bunlardan dördü simorfik değildir: pg, pmg, pgg ve p4g.
- Bir soru şeması, bir desenin grubunu adlandırır (@fig:wpg-flowchart). Bir temel bölgenin alanı, bir hücrenin alanının $\lvert G_0 \rvert$'a bölünmesiyle bulunur (@def:wpg-fundamental-domain, @prop:wpg-domain-area). Her grubun orbifold imzasının bedeli $2$'dir (@def:wpg-orbifold-signature, @thm:wpg-cost).
- Bir program bir tabanı indirger (@alg:wpg-lattice-reduce) ve bir grubu üreteçlerinden adlandırır (@alg:wpg-identify).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\Lambda$ | bir grubun öteleme vektörlerinin kafesi | @sec:wpg-discrete |
| $G_0$ | bir izometri grubunun nokta grubu, yani doğrusal kısımlarının grubu | @sec:wpg-discrete |
