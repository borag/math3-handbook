---
title: Özet
source: content/A2-advanced-linear-algebra/02-quotients/summary.md
source_hash: "e254c157"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Bir $W$ alt uzayının yan kümesi, $v + W$ biçimindeki bir kümedir. İki yan küme ya eşittir ya da ayrıktır ve ancak ve ancak $u - v \in W$ ise $u + W = v + W$ olur (@prop:quo-coset-equal). Çözümü olan bir $Ax = b$ sisteminin çözüm kümesi, $\ker A$ çekirdeğinin bir yan kümesidir.
- Yan kümeler, $(u + W) + (v + W) = (u + v) + W$ ve $c(v + W) = cv + W$ kurallarıyla $V/W$ bölüm uzayını oluşturur. Bu kurallar temsilcilerin seçimine bağlı değildir. $q(v) = v + W$ bölüm dönüşümü doğrusaldır ve örtendir, çekirdeği $W$'dir.
- $W$'nin bir tabanı $V$'nin bir tabanına genişletilirse, yeni vektörlerin yan kümeleri $V/W$'nin bir tabanını oluşturur. Sonlu boyutta $\dim V/W = \dim V - \dim W$ olur (@thm:quo-dimension).
- $F^n/W$ içinde her yan kümenin tek bir normal biçimi vardır. Bu biçim, $W$'nin indirgenmiş basamak biçimindeki tabanına göre indirgeme yapılarak bulunur (@alg:quo-normal-form).
- $W$ üzerinde sıfır olan bir doğrusal dönüşüm, $V/W$ üzerinden tek bir biçimde çarpanlara ayrılır (@thm:quo-universal). Birinci izomorfizma teoremi: $V/\ker T \cong \operatorname{im} T$. Bu teorem rank-sıfırlık teoremini yeniden verir.
- İkinci izomorfizma teoremi: $U/(U \cap W) \cong (U + W)/W$. Üçüncüsü: $U \subseteq W$ için $(V/U)/(W/U) \cong V/W$. $V/U$'nun alt uzayları, $V$'nin $U$'yu içeren alt uzaylarıyla eşleşir.
- $W$'nin eş boyutu $\dim V/W$'dir. Sonsuz boyutta bile sonlu olabilir. Bir $p$ polinomunun katlarının $F[x]$ içindeki eş boyutu $\deg p$'dir ve kalan, normal biçimdir.
- Bir dönüşüm dizisinde her görüntü bir sonraki çekirdeğe eşitse diziye tam dizi denir. Vektör uzaylarının her $0 \to U \to V \to W \to 0$ kısa tam dizisi parçalanır, dolayısıyla $\dim V = \dim U + \dim W$ olur. Değişmeli gruplar için bu durum geçerli olmayabilir.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $V/W$ | bir vektör uzayının bir alt uzaya göre bölüm uzayı | @sec:quo-quotient-space |
| $\operatorname{codim} W$ | bir alt uzayın eş boyutu | @sec:quo-codimension |
