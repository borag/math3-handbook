---
title: Özet
source: content/A4-rings/08-modules/summary.md
source_hash: "700a3ff7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Değişmeli bir $R$ halkası üzerinde bir modül, $R$'nin elemanlarıyla bir vektör uzayının kurallarına uyan bir çarpımı olan değişmeli bir gruptur (@def:modh-module). Vektör uzayları bir cisim üzerindeki modüllerdir, değişmeli gruplar $\mathbb{Z}$ üzerindeki modüllerdir ve $V$ üzerindeki bir $T$ operatörü $V$'yi $F[x]$ üzerinde bir $V_T$ modülü yapar. Bir modül homomorfizması toplamları ve skalerle çarpımları korur (@def:modh-homomorphism).
- Alt modül, skalerlerle çarpmaya göre kapalı bir alt gruptur ve $M/N$ bölüm modülü yine bir modüldür (@def:modh-submodule, @def:modh-quotient). $V_T$'nin alt modülleri, $T$-değişmez alt uzaylardır. İzomorfizma teoremleri modüller için gruplardaki ve halkalardaki biçimiyle geçerlidir (@thm:modh-isomorphism-theorems).
- $\operatorname{Hom}_R(M, N)$ bir $R$-modülüdür ve $\operatorname{Hom}_R(R, M) \cong M$ olur (@prop:modh-hom-from-r). Bir homomorfizmanın çekirdeği, görüntüsü ve eş çekirdeği vardır. $\mathbb{Z}$ üzerinde $\operatorname{Hom}(\mathbb{Z}/m, \mathbb{Z}/n) \cong \mathbb{Z}/\gcd(m, n)$ olur (@prop:modh-hom-cyclic).
- Ancak ve ancak $N \cap K = 0$ ve $N + K = M$ ise $M = N \oplus K$ olur (@prop:modh-internal). Bir $N$ alt modülü ancak ve ancak $N$'yi sabit bırakan bir $M \to N$ homomorfizması varsa bir direkt toplam terimidir (@prop:modh-summand). $\mathbb{Z}$ üzerinde bir alt modülün tümleyeni olmayabilir: $2\mathbb{Z}$'nin $\mathbb{Z}$ içinde tümleyeni yoktur.
- Bir serbest modülün bir tabanı vardır ve ondan çıkan bir homomorfizma tabanı istediği yere gönderebilir (@thm:modh-free-universal). Her modül, bir serbest modülün bölüm modülüdür (@prop:modh-quotient-of-free). Sıfırdan farklı değişmeli bir halka üzerinde $R^m \cong R^n$ yalnızca $m = n$ ise olur (@thm:modh-rank). $R$ üzerinde bir matris ancak ve ancak determinantı bir tersinir eleman ise tersinirdir. $\mathbb{Z}/n$ ve $\mathbb{Q}$, $\mathbb{Z}$ üzerinde serbest değildir (@prop:modh-q-not-free).
- Bir $0 \to N \to M \to P \to 0$ kısa tam dizisi ancak ve ancak dönüşümlerle uyumlu bir biçimde $M \cong N \oplus P$ ise parçalanır (@thm:modh-split). Serbest bir modülle biten her kısa tam dizi parçalanır (@prop:modh-free-splits). $0 \to \mathbb{Z}/2 \to \mathbb{Z}/4 \to \mathbb{Z}/2 \to 0$ dizisi parçalanmaz.
- $Rm \cong R/\operatorname{Ann}(m)$ olur (@prop:modh-cyclic). Bir tamlık bölgesi üzerinde burulma elemanları bir alt modül oluşturur ve $M/M_{\mathrm{tors}}$ burulmasızdır (@prop:modh-torsion-submodule).
- Bir $A$ matrisi, $R^n / AR^k$ modülünü sunar (@def:modh-presentation). Denk matrisler izomorf modülleri sunar ve $xI - A$, $F[x]$ üzerinde $V_A$'yı sunar. $\mathbb{Z}$ üzerinde sütunları basamak biçimine indirmek, $\mathbb{Z}^n / A\mathbb{Z}^k$'nin mertebesini pivotların çarpımı olarak verir. Kare bir matris için bu mertebe $|\det A|$'dır (@alg:modh-quotient-order, @prop:modh-quotient-order).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $V_T$ | $V$ üzerindeki bir $T$ operatörünün $F[x]$ üzerindeki modülü | @sec:modh-modules |
| $\operatorname{Hom}_R(M, N)$ | $M$'den $N$'ye homomorfizmaların modülü | @sec:modh-homomorphisms |
| $\operatorname{coker} \varphi$ | $\varphi$'nin eş çekirdeği, yani hedefinin görüntüsüne göre bölüm modülü | @sec:modh-homomorphisms |
| $M \oplus N$ | iki modülün direkt toplamı | @sec:modh-direct-sums |
| $\operatorname{Ann}(m)$ | $m$'nin sıfırlayanı, $rm = 0$ olan $r$ skalerleri | @sec:modh-torsion |
| $M_{\mathrm{tors}}$ | bir tamlık bölgesi üzerindeki modülün burulma alt modülü | @sec:modh-torsion |
