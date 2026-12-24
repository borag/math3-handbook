---
title: "Özet"
source: content/A8-representations-of-finite-groups/07-burnside-paqb/summary.md
source_hash: "94e47b5b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Bir cebirsel tam sayı, $\mathbb{Z}[x]$'in monik bir polinomunun köküdür. Bir sayı ancak ve ancak $1$'i içeren sonlu üreteçli bir $\mathbb{Z}$-modülünü çarparak kendi içine götürüyorsa bir cebirsel tam sayıdır (@def:bpq-algebraic-integer, @prop:bpq-module-criterion).
- Cebirsel tam sayılar bir halka oluşturur, rasyonel bir cebirsel tam sayı bir tam sayıdır ve karakter değerleri cebirsel tam sayılardır (@thm:bpq-ring, @prop:bpq-rational, @prop:bpq-character-values).
- $\omega_\chi(C) = |C|\chi(g)/\chi(1)$ merkezî karakterleri cebirsel tam sayılardır, dolayısıyla $\chi(1)$, $|G|$'yi, hatta $[G : Z(G)]$'yi böler (@prop:bpq-central-integral, @thm:bpq-degree-divides, @cor:bpq-center-degree).
- İlkel birim kökleri üzerinden toplamlar tam sayıdır ve birim köklerinin, yoldaşları cebirsel tam sayı olan bir ortalaması $0$'dır ya da mutlak değeri $1$'dir (@prop:bpq-primitive-sums, @lem:bpq-average).
- $\gcd(|C|, \chi(1)) = 1$ ise $\chi(g) = 0$ ya da $|\chi(g)| = \chi(1)$ olur (@thm:bpq-class-lemma). Büyüklüğü $p^k > 1$ olan bir sınıfı bulunan bir grup basit değildir (@thm:bpq-prime-power-class).
- Mertebesi $p^aq^b$ olan her grup çözülebilirdir (@thm:bpq-burnside).
- Bir Frobenius grubunun çekirdeği, tümleyeni $H$ olan bir normal alt gruptur ve $\theta_\psi$ karakterlerinin çekirdeklerinin kesişimi olarak bulunur (@thm:bpq-frobenius-kernel).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\mathbb{Z}[\alpha]$ | $f$ tam sayı katsayılı bir polinom olmak üzere $f(\alpha)$ sayılarının halkası | @sec:bpq-integers |
| $\omega_\chi(C)$ | $C$'nin sınıf toplamının $\chi$'nin temsilindeki etkisini veren skaler, $C$'nin büyüklüğü çarpı $\chi(g)/\chi(1)$ | @sec:bpq-degrees |
| $r_n(k)$ | ilkel $n$. birim köklerinin $k$'inci kuvvetlerinin toplamı | @sec:bpq-class-lemma |
| $\alpha_j$ | birim köklerinin bir $\alpha$ ortalamasının, her kökün $j$'inci kuvveti alınarak elde edilen yoldaşı | @sec:bpq-class-lemma |
| $\theta_\psi$ | bir Frobenius grubunun, tümleyenin $\psi$ karakterini genişleten indirgenemez karakteri | @sec:bpq-frobenius |
