---
title: Özet
source: content/F1-proofs/05-functions/summary.md
source_hash: "270fd42f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Bir $f \colon A \to B$ fonksiyonu, $A$ tanım kümesinin her $a$ elemanına, $B$ değer kümesinde tek bir $f(a)$ değeri karşılık getirir (@def:function). $\Gamma_f$ grafiği, $(a, f(a))$ ikililerinin kümesidir. Bu küme, $A \times B$ kümesinin her $a$ için tek bir ikili içeren bir alt kümesidir (@def:graph-of-function). Tanım kümesi ve değer kümesi aynı olan iki fonksiyon, değerleri aynıysa eşittir (@prop:fun-equal-functions). $f(A)$ görüntü kümesi, değerlerin kümesidir.
- Bir kümenin $f(S)$ görüntüsü, $S$ üzerindeki değerlerin kümesidir. $f^{-1}(T)$ ters görüntüsü, $f$'nin $T$ içine gönderdiği elemanların kümesidir ve her fonksiyon için vardır. Ters görüntüler birleşimi, kesişimi ve tümleyeni korur (@prop:preimage-laws). Görüntüler birleşimi korur ama kesişimi korumaz.
- $g \circ f$ bileşkesi önce $f$'yi, sonra $g$'yi uygular (@def:composition). Bileşke işlemi birleşmelidir ama değişmeli değildir ve $\operatorname{id}_A$ birim fonksiyonları hiçbir şeyi değiştirmez.
- $f(a) = f(a')$ eşitliği $a = a'$ eşitliğini gerektiriyorsa fonksiyon birebir, değer kümesinin her elemanı bir değerse örten, ikisi birden doğruysa birebir örten olur. Bileşkeler bu özelliklerin her birini korur (@prop:comp-injective, @prop:comp-surjective). Cevaplar tanım kümesine ve değer kümesine bağlıdır.
- Bir fonksiyonun, ancak ve ancak birebir örten ise $f^{-1} \circ f = \operatorname{id}_A$ ve $f \circ f^{-1} = \operatorname{id}_B$ eşitliklerini sağlayan bir $f^{-1}$ ters fonksiyonu vardır (@thm:bijective-iff-inverse). Yalnızca bir ters fonksiyon vardır, grafiği $f$'nin grafiğinin $y = x$ doğrusuna göre yansımasıdır ve $(g \circ f)^{-1} = f^{-1} \circ g^{-1}$ olur.
- Sol ters, fonksiyonu birebir yapar, sağ ters ise örten yapar (@prop:left-inverse-injective). Boş olmayan bir küme üzerindeki her birebir fonksiyonun bir sol tersi vardır ve her örten fonksiyonun seçim aksiyomu sayesinde bir sağ tersi vardır.
- Bir $(a_n)$ dizisi, $\mathbb{N}$ üzerinde bir fonksiyondur. $n$ uzunluğunda bir liste $\{1, \dots, n\}$ üzerinde bir fonksiyondur. Bir indisli aile, indis kümesi üzerinde bir fonksiyondur. $m$ elemanlı bir kümeden $n$ elemanlı bir kümeye giden $n^m$ fonksiyon vardır.
- Lean'de `α` tipinden `β` tipine giden fonksiyonlar `α → β` tipini oluşturur. Mathlib'in `Function.Injective` ve `Function.Surjective` tanımları bu bölümün tanımlarıdır.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $f \colon A \to B$ | $A$ tanım kümesinden $B$ değer kümesine giden bir $f$ fonksiyonu | @sec:rules-and-graphs |
| $f(a)$ | $f$'nin $a$'daki değeri ya da bir kümenin görüntüsü | @sec:rules-and-graphs |
| $x \mapsto x^2$ | $x$'i $x^2$'ye gönderen fonksiyon | @sec:rules-and-graphs |
| $\Gamma_f$ | $f$ fonksiyonunun grafiği | @sec:rules-and-graphs |
| $f^{-1}(T)$ | $T$ kümesinin $f$ altındaki ters görüntüsü | @sec:image-preimage |
| $g \circ f$ | $g$ ile $f$'nin bileşkesi, önce $f$ sonra $g$ | @sec:composition |
| $\operatorname{id}_A$ | $A$ kümesinin birim fonksiyonu | @sec:composition |
| $f^{-1}$ | birebir örten bir $f$ fonksiyonunun ters fonksiyonu | @sec:inverse-functions |
| $(a_n)$ | terimleri $a_n$ olan bir dizi | @sec:sequences-families |
