---
title: Hemen her yerde
source: content/N6-measure/04-measurable-functions/04-mfn-ae.md
source_hash: "c36395f0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir integral sıfır ölçülü kümeleri görmez. Bir fonksiyonu $\mathbb{R}$ üzerinde sayılabilir çoklukta noktada değiştirirseniz Lebesgue integrali değişmez. Bu yüzden sıfır ölçülü bir kümenin dışında birbirine eşit olan iki fonksiyonu aynı fonksiyon saymak isteriz. Bu kısım, bunun ölçülebilirlik açısından ne zaman güvenli olduğunu gösterir.

## Hemen her yerde eşit fonksiyonlar

$(X, \mathcal{A}, \mu)$ bir ölçü uzayı olsun. @def:salg-null-set tanımına göre, $\{f \ne g\}$ kümesi sıfır ölçülü bir kümenin içinde kalıyorsa $\mu$-hemen her yerde $f = g$ olur. Lebesgue ölçüsüyle bu, N3'teki [[almost-everywhere|hemen her yerde]] kavramıdır (@def:leb-almost-everywhere). Örneğin Dirichlet fonksiyonu $\mathbf{1}_{\mathbb{Q}}$, $\mathbb{R}$ üzerinde hemen her yerde $0$'dır, çünkü $\mathbb{Q}$ sayılabilirdir.

H.h.y. eşitlik bir denklik bağıntısıdır. Yalnızca geçişlilik için bir açıklama gerekir: $f = g$ eşitliği sıfır ölçülü bir $Z_1$ kümesinin dışında ve $g = h$ eşitliği sıfır ölçülü bir $Z_2$ kümesinin dışında geçerliyse, $f = h$ eşitliği sıfır ölçülü $Z_1 \cup Z_2$ kümesinin dışında geçerlidir. Aynı biçimde, h.h.y. $f_n \to f$ demek, sıfır ölçülü bir kümenin dışındaki her $x$ için $f_n(x) \to f(x)$ demektir.

@ex:salg-not-complete sorunu göstermişti: hemen her yerde $0$ olan bir fonksiyon ölçülebilir olmak zorunda değildir. Çare, tam ölçüdür.

::: proposition prop:mfn-ae-change (Sıfır ölçülü bir küme üzerindeki değişiklikler)
$(X, \mathcal{A}, \mu)$ tam bir ölçü uzayı olsun.

1. $f : X \to \overline{\mathbb{R}}$ ölçülebilir ve h.h.y. $g = f$ ise $g$ ölçülebilirdir.
2. $f_n$ ölçülebilir ve h.h.y. $f_n \to f$ ise $f$ ölçülebilirdir.
:::

::: proof
1. $Z$, $\{f \ne g\}$ kümesini içeren sıfır ölçülü bir küme olsun. Her $t$ için şu eşitlik geçerlidir:
$$ \{g > t\} = \big(\{f > t\} \setminus Z\big) \cup \big(\{g > t\} \cap Z\big) . $$
Birinci küme ölçülebilirdir. İkincisi, sıfır ölçülü $Z$ kümesinin bir alt kümesidir. $\mu$ tam olduğu için ikinci küme de ölçülebilirdir.
2. $Z$, dışında $f_n \to f$ olan sıfır ölçülü bir küme olsun. $f_n \mathbf{1}_{X \setminus Z}$ fonksiyonları @thm:mfn-operations gereğince ölçülebilirdir ve her noktada $f \mathbf{1}_{X \setminus Z}$ fonksiyonuna yakınsar. Bu limit @thm:mfn-limits gereğince ölçülebilirdir ve $Z$ dışında $f$'ye eşittir. İspatı madde 1 tamamlar.
:::

## Borel ve Lebesgue ölçülebilir fonksiyonlar

$\mathbb{R}$ üzerinde iki σ-cebir söz konusudur. $f : \mathbb{R} \to \mathbb{R}$ fonksiyonunun $\{f > t\}$ kümeleri Borel kümesiyse $f$ Borel ölçülebilir bir fonksiyondur. Bu kümeler [[lebesgue-measurable-set|Lebesgue ölçülebilir kümeler]] ise $f$ Lebesgue ölçülebilir fonksiyondur (@def:omeas-lebesgue-measure). Her Borel ölçülebilir fonksiyon Lebesgue ölçülebilirdir. Lebesgue ölçüsü tamdır, bu yüzden @prop:mfn-ae-change ona uygulanır. Onu kullanmanın başlıca nedeni budur.

Bunun karşıtı doğru değildir. @exr:omeas-non-borel gereğince, ölçüsü $0$ olan ve Borel kümesi olmayan bir Lebesgue ölçülebilir $A$ kümesi vardır. O zaman $\mathbf{1}_A$ Lebesgue ölçülebilirdir ve hemen her yerde $0$'dır, ama Borel ölçülebilir değildir. Bir sonraki sonucun gösterdiği gibi, tek fark türü budur.

::: proposition prop:mfn-borel-version (Her sınıfta bir Borel fonksiyonu)
$f : \mathbb{R} \to \mathbb{R}$ Lebesgue ölçülebilir olsun. O zaman $f = g$ hemen her yerde olacak biçimde Borel ölçülebilir bir $g$ fonksiyonu vardır.
:::

::: proof
Her $q$ rasyonel sayısı için $\{f > q\}$ kümesi Lebesgue ölçülebilirdir. @cor:omeas-borel-modulo-null gereğince bu küme $B_q \cup N_q$ biçimindedir. Burada $B_q$ bir Borel kümesidir ve $N_q$, sıfır ölçülü bir Borel kümesi olan $Z_q$ içindedir. $Z = \bigcup_q Z_q$ olsun. Bu, sıfır ölçülü bir Borel kümesidir. $Z$ dışında $g = f$ ve $Z$ üzerinde $g = 0$ alın. $N_q \subseteq Z$ olduğundan $\{f > q\} \setminus Z = B_q \setminus Z$ olur. Bir noktada $f(x) > t$ olması, $q > t$ olan bir $q$ rasyonel sayısı için $f(x) > q$ olmasıyla aynı şeydir. Böylece her $t$ gerçek sayısı için şu eşitlik geçerlidir:
$$ \{g > t\} = \bigcup_{q > t} \big(B_q \setminus Z\big) \ \cup \ \big(Z \text{ eğer } t < 0\big) , $$
Burada $q$ rasyonel sayılar üzerinde dolaşır. Bu bir Borel kümesidir, dolayısıyla $g$ Borel ölçülebilirdir ve $\{f \ne g\} \subseteq Z$ olur.
:::

Sıfır ölçülü kümeleri görmeyen integral soruları için Borel ve Lebesgue ölçülebilir fonksiyonlar aynıdır. Fark bileşkelerde ortaya çıkar. $g$ Borel ölçülebilir ve $f$ Lebesgue ölçülebilir ise $g \circ f$, @prop:mfn-composition gereğince Lebesgue ölçülebilirdir, ama $f \circ g$ olmak zorunda değildir (@exr:mfn-composition-lebesgue). Pek çok kitabın bir bileşkenin dış fonksiyonunun Borel fonksiyonu olmasını istemesinin nedeni budur.

::: check chk:mfn-ae
1. $\mathbb{R}$ üzerinde $f = \mathbf{1}_{\mathbb{Q}}$ ve $g = \mathbf{1}_{\mathbb{Q} \cap [0, 1]} + 2 \cdot \mathbf{1}_{\{\sqrt 2\}}$ olsun. $f$ ve $g$ Lebesgue ölçüsüne göre hemen her yerde eşit midir? $\delta_{\sqrt 2}$-hemen her yerde eşit midir?
2. $[0, 1]$ üzerinde $f_n(x) = x^n$ olsun. Hemen her yerde $f_n$'nin limiti olan ve sürekli olan bir fonksiyon bulun.
:::
