---
title: "Bağlantı: temel sayı teorisinde değerlemeler"
source: content/A7-commutative-algebra/10-valuations-dedekind/08-dede-link-t1.md
source_hash: "2c3e8b18"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

T1 Temel Sayı Teorisi, bir asalın bir tam sayıdaki üssüyle çalışır. T1'i bilen bir okur, onun bazı kısımlarını bu bölümün dilinde okuyabilir. Sonraki bölümler bu kısma dayanmaz.

## Üsler, kaldırma ve iki karenin toplamları {#sec:dede-link-t1-dictionary link=T1}

@def:cheb-valuation tanımındaki $v_p(n)$ sayısı, $\mathbb{Z}_{(p)}$ DVR'sinin değerlemesi altında $n$'nin değeridir. T1 onu sıfırdan farklı tam sayılar için tanımlar ve $v_p(a/b) = v_p(a) - v_p(b)$ onu $\mathbb{Q}^\times$'e genişletir. $n = \pm\prod_p p^{v_p(n)}$ formülü, $\mathbb{Z}$ için @thm:dede-factorization teoremidir. Ancak ve ancak her $p$ için $v_p(m) \le v_p(n)$ ise $m \mid n$ olduğu önermesi, @eq:dede-exponents sonrasındaki karşılaştırmadır.

Bir polinomun $p$ modülündeki bir kökü, $p^2$ modülündeki köklere birkaç biçimde kaldırılabilir ya da hiç kaldırılamayabilir. Basit bir kökü @thm:zn-hensel, $p$'nin her kuvvetine tek bir biçimde kaldırır. Kaldırmaların limiti, $p$-adik tam sayıların $\mathbb{Z}_p$ halkasında yaşar; bu da yerel üreteci $p$ olan bir DVR'dir. Bu kaldırmanın evi T1'dir.

@thm:sqs-two-squares gereğince bir $n \ge 1$ tam sayısı ancak ve ancak her $q \equiv 3 \pmod 4$ asalı onu çift bir kuvvetle bölüyorsa iki karenin toplamıdır. $\mathbb{Z}[i]$ halkası bir esas ideal bölgesidir, dolayısıyla ancak ve ancak $\mathbb{Z}[i]$'nin normu $n$ olan bir ideali varsa bazı tam sayılar için $n = a^2 + b^2$ olur. @prop:intx-gaussian-fibres gereğince $\mathbb{Z}[i]$'nin asallarının normu $2$'dir ya da $p \equiv 1 \pmod 4$ için $p$'dir ya da $q \equiv 3 \pmod 4$ için $q^2$'dir. @thm:dede-factorization ve @lem:dede-norm gereğince ideallerin normları bu sayıların çarpımlarıdır. Böyle bir çarpımda her $q$'nun üssü çift sayıdır ve öteki asalların her üssü ortaya çıkar. Bu, T1'in teoremidir.

$\mathbb{Z}[\sqrt{-5}]$ için aynı argüman $a^2 + 5b^2$ sayılarını değil, ideallerin normlarını sayar. $P$ idealinin normu $2$'dir, ama $2$ bu biçimde değildir. Engel, sınıf grubudur.
