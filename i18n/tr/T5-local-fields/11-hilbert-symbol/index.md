---
title: $\mathbb{Q}_p$ üzerinde kuadratik formlar ve Hilbert sembolü
source: content/T5-local-fields/11-hilbert-symbol/index.md
source_hash: "cb5d0a5e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$x^2 + y^2 = 3z^2$ denkleminin, en az biri sıfırdan farklı olan rasyonel sayılarla bir çözümü var mıdır? Varsa $\mathbb{R}$'de ve her $\mathbb{Q}_p$ cisminde de vardır. Bu yüzden önce bu cisimlere bakıyoruz ve orada soru çok daha kolaydır. @fig:lqfm-opening dört denklem için cevabı gösterir. Her denklem için yalnızca birkaç yer kötüdür ve kötü yerlerin sayısı her satırda çift sayıdır.

::: figure fig:lqfm-opening {fig=t5-lqfm-opening width=0.95}
$c = 5, 3, -1, -3$ için $x^2 + y^2 = cz^2$ denklemleri. Solda gerçek düzlemdeki $x^2 + y^2 = c$ eğrisi vardır; bu eğri $c < 0$ için boştur. Dolu bir kutu kötü bir yerdir: denklemin bu cisimde yalnızca sıfır çözümü vardır. $p > 7$ asallarında dört denklemden hiçbiri kötü değildir.
:::

Bu bölüm soruyu bir yerel cisim üzerinde, herhangi bir sayıda değişkeni olan her kuadratik form için cevaplar. Ana araç, değerleri $1$ ve $-1$ olan bir $(a, b)$ sembolüdür. Onu Hilbert tanıttı ve sembol, $z^2 = ax^2 + by^2$ denkleminin sıfırdan farklı bir çözümü olup olmadığını söyler. Bölüm 7'nin norm indeksi üzerine teoremi, bu sembolü iki bileşeninde de çarpımsal yapar. Demek ki onunla hesap yapabiliriz ve kısa bir formül onun $\mathbb{Q}_p$ üzerindeki değerini verir.

Böyle sembollerin bir çarpımı, bir kuadratik formun, diskriminantın yanındaki ikinci değişmezidir. Rank, diskriminant ve Hasse'nin bu değişmezi, formun bir sıfırı olup olmadığını, hangi sayıları temsil ettiğini ve başka hangi formlara denk olduğunu belirler. Beş değişkenden itibaren her zaman bir sıfır vardır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir cisim üzerindeki bir kuadratik formu hiperbolik kısımlara ve sıfırı olmayan bir kısma ayırmak;
- eleman sayısı tek sayı olan sonlu bir cisim üzerindeki kuadratik formları sınıflandırmak;
- $\mathbb{Q}_p$'deki iki sayının Hilbert sembolünü elle hesaplamak;
- $\mathbb{Q}_p$ üzerindeki bir kuadratik formun bir sıfırı olup olmadığına karar vermek ve verilen bir duyarlıkla bir sıfır bulmak;
- $\mathbb{Q}_p$ üzerindeki iki kuadratik formun denk olup olmadığına karar vermek ve sınıfları saymak;
- bir yerel cisim üzerinde bölme cebiri olan biricik kuaterniyon cebirini betimlemek.

## Ön koşullar

A2'den bir cisim üzerindeki kuadratik formlar ve onların köşegen biçimi gerekir (@def:form-quadratic-field, @thm:form-orthogonal-basis). Bölüm 3'ten Newton yöntemi (@prop:lhen-newton), Bölüm 4'ten kare sınıfları gerekir (@cor:lcdv-square-classes, @ex:lcdv-square-classes-two). Kısım 4, dallanmamış bir genişlemeden gelen normları ve asal derecede norm indeksini kullanır (@prop:lunr-norm-units, @thm:lrmg-norm-index). Yalnızca $\mathbb{Q}_p$ üzerine olanları okuyorsanız Kısım 1-7 için Bölüm 4-8'den hiçbir şey gerekmez. Kareler @prop:padl-squares içindedir ve @sec:lqfm-formulas kısmındaki doğrudan ispat normların yerini tutar. Kısım 8, A6'nın kuaterniyon cebirlerini kullanır (@def:csa-quaternion-algebra, @prop:csa-quaternion-simple).

Bir *yerel cisim*, @def:lcmp-local-field tanımındaki gibi, Arşimetçi değildir. Bir $K$ yerel cismi için $\pi$, $k$, $q$, $\mathcal{O}_K$, $U_K$ ve $v_K$ harfleri sırasıyla bir yerel üreteç, kalan sınıfı cismi, onun eleman sayısı, değerleme halkası, birimler grubu ve değerlemedir. Bütün cisimlerin karakteristiği $2$'den farklıdır, ama kalan sınıfı cisminin karakteristiği $2$ olabilir.
