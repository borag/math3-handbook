---
title: Özet
source: content/A1-linear-algebra/05-dimension/summary.md
source_hash: "262a9a6a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- $\mathbf{v}_1, \dots, \mathbf{v}_k$ vektörleri, $\mathbf{0}$ vektörünü yalnızca aşikâr bileşim verdiğinde doğrusal bağımsızdır (@def:linearly-independent). Bu vektörler, ancak ve ancak biri diğerlerinin doğrusal bileşimi olduğunda doğrusal bağımlıdır. Germenin dışından bir vektör eklemek bir listenin bağımsızlığını korur.
- $A$ matrisinin sütunları, ancak ve ancak $N(A) = \{\mathbf{0}\}$ olduğunda, yani her sütun bir pivot sütunu olduğunda bağımsızdır (@prop:independence-test).
- Değişim lemması: $n$ vektörün germesinde bulunan $m$ bağımsız vektör için $m \le n$ olur (@thm:exchange). İspat, soruyu denklemlerden daha çok bilinmeyeni olan bir homojen denklem sistemine dönüştürür.
- Taban, uzayı geren bağımsız bir listedir. Her vektör, bir tabanın doğrusal bileşimi olarak tek bir biçimde yazılır. Sonlu her geren liste bir taban içerir ve her bağımsız liste bir tabana tamamlanabilir (@thm:basis-exists).
- Sonlu boyutlu bir uzayın bütün tabanları aynı uzunluktadır. Bu sayıya uzayın boyutu denir: $\dim \mathbb{R}^n = n$, $\dim \mathcal{P}_n = n + 1$, $\dim \mathbb{R}^{m \times n} = mn$. Bir alt uzayın boyutu, uzayın kendisi olmadığı sürece daha küçüktür. $n$ boyutlu bir uzayda $n$ vektör, bağımsız olduklarında ya da uzayı gerdiklerinde bir tabandır.
- $A$ matrisinin pivot sütunları $C(A)$ için bir tabandır ve temel çözümler $N(A)$ için bir tabandır. Yani $\dim C(A) = \operatorname{rank} A$ ve $\dim N(A) = n - \operatorname{rank} A$ olur.
- Koordinat vektörü $[\mathbf{x}]_{\mathcal{B}}$, $\mathbf{x}$ vektörünün $\mathcal{B}$ tabanındaki ağırlıklarını sıralar. Koordinatlar toplamlara ve katlara uyar, bu yüzden $n$ boyutlu bir uzay $\mathbb{F}^n$ gibi davranır. $\mathbb{R}^n$ içinde $[\mathbf{x}]_{\mathcal{B}} = B^{-1}\mathbf{x}$ olur.
- Rankı $r$ olan $m \times n$ bir matrisin dört temel alt uzayı vardır. Satır uzayı $C(A^{\mathsf T})$ ve sıfır uzayı $N(A)$, $\mathbb{R}^n$ içinde bulunur ve boyutları $r$ ile $n - r$'dir. Sütun uzayı $C(A)$ ve sol sıfır uzayı $N(A^{\mathsf T})$, $\mathbb{R}^m$ içinde bulunur ve boyutları $r$ ile $m - r$'dir. $[\,A \mid I\,]$ matrisinin tek bir indirgemesi her birinin tabanını verir. Satır rankı sütun rankına eşittir (@thm:row-rank-column-rank).
- $U$ ve $W$ alt uzayları için $\dim (U + W) + \dim (U \cap W) = \dim U + \dim W$ olur (@thm:dimension-of-sum). Bu yüzden $\mathbb{R}^3$ içinde $\mathbf{0}$ noktasından geçen iki düzlem her zaman en azından bir doğru boyunca kesişir.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\dim V$ | $V$'nin boyutu, bir tabandaki vektörlerin sayısı | @sec:dimension-of-a-space |
| $[\mathbf{x}]_{\mathcal{B}}$ | $\mathbf{x}$ vektörünün $\mathcal{B}$ tabanındaki koordinat vektörü | @sec:coordinate-vectors |
| $C(A^{\mathsf T})$ | $A$'nın satır uzayı, satırlarının germesi | @sec:four-subspaces |
| $N(A^{\mathsf T})$ | $A$'nın sol sıfır uzayı, $\mathbf{y}^{\mathsf T}A = \mathbf{0}^{\mathsf T}$ olan $\mathbf{y}$ vektörleri | @sec:four-subspaces |
