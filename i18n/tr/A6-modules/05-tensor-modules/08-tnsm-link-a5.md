---
title: Galois genişlemeleri
source: content/A6-modules/05-tensor-modules/08-tnsm-link-a5.md
source_hash: "a03cad09"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Galois genişlemeleri {#sec:tnsm-a5-link link=A5}

Bu isteğe bağlı kısım Galois teorisine bağlanır. A5, Bölüm 4 ve 6, sonlu bir $K/k$ genişlemesini minimal polinomlar ve otomorfizmalar yoluyla inceler. @sec:tnsm-fields ikinci bir bakış önerir: $K \otimes_k K$ cebiri. Bu cebir @ex:tnsm-sqrt2 içinde $K \times K$, @ex:tnsm-cube-root içinde $K$ ile daha büyük bir cismin çarpımıdır, @ex:tnsm-inseparable içinde ise sıfırdan farklı bir nilpotent eleman içerir.

Tek nilpotent elemanı $0$ olan değişmeli bir halkaya indirgenmiş halka denir.

1. Sonlu bir $K/k$ genişlemesi ancak ve ancak $K \otimes_k K$ indirgenmiş ise [[separable-extension|ayrılabilir]]dir.
2. Derecesi $n$ olan sonlu bir $K/k$ genişlemesi, ancak ve ancak $K$ sağ çarpan üzerinde etki etmek üzere $K$-cebirleri olarak $K \otimes_k K \cong K^n$ ise bir [[galois-extension|Galois]] genişlemesidir.

Birinci madde için $K/k$ ayrılabilir olsun (@def:sepn-separable). @thm:sepn-primitive-element gereğince $K = k(\alpha) \cong k[x]/(f)$ olur. Burada $f$, $\alpha$'nın minimal polinomudur. $f$'nin katlı kökü olmadığı için @thm:tnsm-fields, $K \otimes_k K$ halkasını cisimlerin bir çarpımı yapar. Tersine, $\beta \in K$ ayrılabilir olmayan bir eleman olsun ve $k$ üzerindeki minimal polinomu $m_\beta$ olsun. O zaman $k$'nin karakteristiği $p > 0$'dır ve @prop:sepn-inseparable-form, $q(\beta^p) = 0$ olmak üzere $m_\beta = q(x^p)$ verir. Böylece $K[y]$ içinde $y - \beta^p$, $q(y)$'yi böler ve $K[x]$ içinde $(x - \beta)^p = x^p - \beta^p$, $m_\beta$'yı böler. @thm:tnsm-fields gereğince $K \otimes_k k(\beta) \cong K[x]/(m_\beta)$ halkasında sıfırdan farklı bir nilpotent eleman vardır. $K$'nin $k$ üzerinde, $k(\beta)$'nın bir tabanını genişleten bir tabanı, $K \otimes_k k(\beta)$ halkasını $K \otimes_k K$ halkasının bir alt halkası yapar (@prop:tnsm-direct-sums). Bu yüzden $K \otimes_k K$ indirgenmiş değildir.

İkinci madde için $K/k$, grubu $G$ olan bir Galois genişlemesi olsun. O zaman $K = k(\alpha)$ olur ve $\alpha$'nın minimal polinomu $f$, $K$ üzerinde $\sigma \in G$ için $n$ farklı $x - \sigma(\alpha)$ çarpanına parçalanır. Böylece @thm:tnsm-fields şunu verir:
$$ K \otimes_k K \cong K[x]/(f) \cong K^n, \qquad a \otimes b \mapsto \bigl(\sigma(a)b\bigr)_{\sigma \in G} . $$
Tersine, $K$-cebirleri olarak $K \otimes_k K \cong K^n$ olsun. Bir $K^n \to K$ $K$-cebiri dönüşümü, standart idempotent elemanlardan birini $1$'e, diğerlerini $0$'a gönderir. Bu yüzden bu dönüşümler $n$ izdüşümdür. Her biri bir $\pi : K \otimes_k K \to K$ $K$-cebiri dönüşümü verir. O zaman $\sigma(a) = \pi(a \otimes 1)$, bir $K \to K$ $k$-gömmesidir. $K$ sonlu boyutlu olduğu için bu gömme örtendir ve $\pi(a \otimes b) = \sigma(a)b$ olur. Böylece $n$ tane $\pi$ dönüşümü $n$ farklı otomorfizma verir ve $|\operatorname{Aut}(K/k)| \geq n = [K : k]$ olur. @prop:sepn-aut-equality içindeki $|\operatorname{Aut}(K/k)| \leq [K : k]$ sınırı eşitliği verir. @thm:ftgt-galois-equiv teoremindeki (c) koşulu gereğince $K/k$ bir Galois genişlemesidir.

@ex:tnsm-cube-root orta durumdur: $\mathbb{Q}(\sqrt[3]{2})/\mathbb{Q}$ ayrılabilirdir ama Galois değildir. Tensör karesi cisimlerin bir çarpımıdır ve tek otomorfizması için bir $K$ çarpanı vardır.
