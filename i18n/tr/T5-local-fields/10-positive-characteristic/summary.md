---
title: "Özet"
source: content/T5-local-fields/10-positive-characteristic/summary.md
source_hash: "fc4d06a9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $\mathbb{F}_q(t)$'nin yerleri, monik indirgenemez polinomlar ve $\infty$'dur. Tek sayı olan $q$ için bir yer, bir kuadratik genişlemede tek bir kurala göre parçalanır, atıl kalır ya da dallanır ve özel bir $2$ asalı yoktur (@prop:lpos-quadratic).
- $\mathbb{F}_q((t))$ cisminin, verilen bir cebirsel kapanışta derecesi $p$ olan tam olarak bir ayrılamaz genişlemesi vardır (@prop:lpos-inseparable).
- $\mathbb{F}_q((t))$'nin derecesi $p$ olan her devirli genişlemesi, indirgenmiş bir $a$ ile bir $y^p - y = a$ denkleminden gelir. İndirgenmiş elemanın kutbu $m$ sıçramasını verir ve diferentin üssü $(p - 1)(m + 1)$'dir (@thm:lpos-artin-schreier). $p \nmid m$ olan her $m \geq 1$ bir sıçramadır, dolayısıyla böyle sonsuz sayıda genişleme vardır (@cor:lpos-infinitely-many).
- Tek sayı olan $q$ ve farklı monik indirgenemez $P$ ve $Q$ için iki sembolün çarpımı $(-1)^{\frac{q - 1}2\deg P\deg Q}$'dur (@thm:lpos-reciprocity). İspat sembolü bir resültantın bir kuvveti olarak yazar.
- $\mathbb{F}_q[t]$'nin zeta fonksiyonu, $u = q^{-s}$ ile $\frac1{1 - qu}$'dur. $F(\sqrt g)$'nin L-fonksiyonu, derecesi en çok $\deg g - 1$ olan bir polinomdur (@prop:lpos-zeta).
- Carlitz'in $C_P(x)$ polinomunun sıfırları $\mathbb{F}_q(t)$'nin, grubu $(A/P)^\times$ olan bir Galois genişlemesini üretir. Monik indirgenemez polinomlar arasında yalnızca $P$ onda dallanır (@thm:lpos-carlitz).
- Derecelerin toplamı değişken sayısından küçükse $\mathbb{F}_q$ üzerindeki ortak sıfırların sayısı $p$'ye bölünür (@thm:lpos-chevalley-warning). Demek ki $\mathbb{F}_q$ bir $C_1$ cismidir.
- $\mathbb{F}_q((t))$ üzerinde derecesi $d$ olan ve $d^2$'den çok değişkeni olan her formun aşikâr olmayan bir sıfırı vardır (@thm:lpos-lang). $\mathbb{Q}_2$ için bu yanlıştır: Terjanian'ın, derecesi $4$ olan formunun $18$ değişkeni ve yalnızca aşikâr sıfırı vardır (@thm:lpos-terjanian).

## Semboller

Bu bölümde $A = \mathbb{F}_q[t]$ ve $F = \mathbb{F}_q(t)$'dir.

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\lvert a \rvert$ | $a \neq 0$ polinomu için $q^{\deg a}$ sayısı | bölümün giriş sayfası |
| $\wp(y)$ | $y \mapsto y^p - y$ dönüşümü | @sec:lpos-artin-schreier |
| $c_0$ | $\mathbb{F}_q$'nun, izi $1$ olan, sabit tutulan bir elemanı | @sec:lpos-artin-schreier |
| $\left(\frac ab\right)$ | polinomlar için kuadratik sembol | @sec:lpos-reciprocity |
| $\chi(c)$ | $c \in \mathbb{F}_q^\times$ bir kareyse $1$, değilse $-1$ | @sec:lpos-reciprocity |
| $\operatorname{Res}(P, Q)$ | resültant | @sec:lpos-reciprocity |
| $Z(u)$ | $u$'ya göre bir seri olarak $\mathbb{F}_q[t]$'nin zeta fonksiyonu | @sec:lpos-zeta |
| $L(u, g)$ | $\sqrt g$ ile genişlemenin L-fonksiyonu | @sec:lpos-zeta |
| $C_a(x)$ | $a \in A$ için Carlitz polinomu | @sec:lpos-carlitz |
| $\Lambda_P$ | $C_P(x)$'in sıfırlarının kümesi | @sec:lpos-carlitz |

## İki sütun

| Soru | $\mathbb{Q}$ ya da $\mathbb{Q}_p$ cismi | $\mathbb{F}_q(t)$ ya da $\mathbb{F}_q((t))$ cismi |
| --- | --- | --- |
| yerel cismin derecesi $p$ olan genişlemeleri | sonlu sayıda | sonsuz sayıda ve yalnız biri ayrılamaz |
| derece $p$ için sıçramalar | en çok $\frac{p\,e_K}{p - 1}$ | $p \nmid m$ olan bütün $m \geq 1$ |
| bütün asallarda dallanmamış genişlemeler | derecesi $n > 1$ olan yok | her $n$ için sabitlerle bir tane |
| Riemann hipotezi | hakem değerlendirmesinden geçmiş ispatı yok (Aralık 2026) | Weil tarafından ispatlandı |
| Galois grubu olarak $(R/P)^\times$ grubu | birim kökler | $C_P(x)$'in sıfırları |
| $17$ değişkenli, derecesi $4$ olan formlar | $p = 2$ için yalnızca aşikâr sıfırı olabilir | her zaman aşikâr olmayan bir sıfırı vardır |
