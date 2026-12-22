---
title: Diferansiyel formlara ilk bakış
source: content/N2-multivariable-calculus/16-differential-forms/index.md
source_hash: "a446ec83"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Gradyan teoremi, Green teoremi, Stokes teoremi ve Gauss teoremi, bir türevin bir küme üzerindeki integralinin, kümenin sınırı üzerindeki bir integrale eşit olduğunu söyler. Türevler farklıdır: gradyan, skaler rotasyonel, rotasyonel ve diverjans. İntegraller de farklıdır: eğriler boyunca, bölgeler üzerinde, yüzeyler üzerinden ve cisimler üzerinde alınırlar. Bu bölüm dört teoremi tek bir teorem olarak yazar:
$$ \int_M d\omega = \int_{\partial M} \omega , $$
Bu yazılış diferansiyel formlar dilindedir (@fig:df-stokes-unified).

::: figure fig:df-stokes-unified {fig=n2-stokes-unified width=1.0}
Kümenin dört boyutunda tek bir teorem. Soldan sağa: iki uç noktası olan bir eğri, sınır eğrisiyle bir düzlem bölgesi, kenarıyla uzayda bir yüzey ve sınır yüzeyiyle bir cisim. Her resmin altında sınır üzerinde integrali alınan $\omega$ formu yer alır: bir fonksiyon, $P \, dx + Q \, dy$ 1-formu, bir iş formu ve bir akı formu. $d\omega$ türevinin integrali küme üzerinde alınır.
:::

$k$ dereceli bir diferansiyel form, $k$ boyutlu bir küme üzerinde integralini aldığımız nesnedir. 1 dereceli bir form, Bölüm 12'deki eğrisel integrallerde olduğu gibi $P \, dx + Q \, dy + R \, dz$ ifadesidir. 2 dereceli bir form, küçük paralelkenarları işaretli alanlarla ölçer ve $dx \wedge dy = -dy \wedge dx$ kama çarpımıyla çalışır. Tek bir $d$ operatörü, yani dış türev, $k$ dereceli formları $k + 1$ dereceli formlara dönüştürür. Uzayda dereceye göre gradyan, rotasyonel ya da diverjans olur. $d(d\omega) = 0$ kuralı, Bölüm 15'teki $\operatorname{curl} \nabla f = \mathbf{0}$ ve $\operatorname{div} \operatorname{curl} \mathbf{F} = 0$ özdeşliklerinin ikisini de içerir.

Formlar pürüzsüz dönüşümler altında iyi davranır. Bir formun bir dönüşümle geri çekmesi, dönüşümü forma yerine koymaktır. Bölüm 11'deki değişken değiştirme formülü de integrallerin geri çekme altında değişmez kaldığı ifadesine dönüşür. Geri çekmeyle, bir formun bir küpün pürüzsüz görüntüsü üzerindeki integralini tanımlarız ve bu tür küpler için Stokes teoremini tek bir hesapla ispatlarız. Sonunda Poincaré lemmasını ifade ederiz. Bu lemma, yıldız biçimli bir kümede her kapalı formun tam olduğunu söyler. Bu lemmanın delikli kümelerde geçersiz olması bizi G4 Manifoldlar cildine götürür.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- vektör analizinin dört teoreminin neden tek bir biçime sahip olduğunu açıklamak ve her birinde formu ve türevi söylemek;
- 1-formlar ve $k$-formlarla hesap yapmak, bunların vektörler üzerindeki değerini bulmak ve bir 1-formun bir eğri boyunca integralini almak;
- kama çarpımlarını hesaplamak ve $\beta \wedge \alpha = (-1)^{kl} \alpha \wedge \beta$ kuralını kullanmak;
- dış türevi hesaplamak, $d \circ d = 0$ eşitliğini ispatlamak ve $\mathbb{R}^3$ içinde gradyanı, rotasyoneli ve diverjansı $d$ cinsinden yazmak;
- geri çekmeleri hesaplamak ve değişken değiştirme formülünü bir integralin geri çekme altında değişmezliği olarak yazmak;
- bir formun bir tekil küp üzerindeki integralini almak, bir küpün sınırını hesaplamak ve küpler için Stokes teoremini ispatlamak;
- Poincaré lemmasını ifade etmek ve kapalı bir formun tam olmak zorunda olmadığını açı formuyla göstermek.

## Ön koşullar

Bölüm 4, 5 ve 6'dan toplam türevi (@def:total-derivative), zincir kuralını (@thm:chain-rule-rn) ve karışık kısmi türevler için Schwarz teoremini (@thm:schwarz) bilmeniz gerekir. Bölüm 10 ve 11'den kutular üzerinde Fubini teoremini (@thm:fubini-box) ve değişken değiştirme teoremini (@thm:change-of-variables) bilmeniz gerekir.

Bölüm 12'den eğrisel integralleri (@def:line-integral-vector), gradyan teoremini (@thm:gradient-theorem), yıldız biçimli kümeleri ve alanlar için Poincaré lemmasını (@def:star-shaped, @thm:poincare-lemma) bilmeniz gerekir. Ayrıca açı formunu (@prop:angle-form-not-exact) bilmeniz gerekir. Bölüm 13'ten Green teoremini (@thm:green-general), Bölüm 14'ten akı integralini (@def:flux-integral) bilmeniz gerekir. Bölüm 15'ten Stokes ve Gauss teoremlerini (@thm:stokes-surface, @thm:gauss-general) ve $\operatorname{curl} \nabla f = \mathbf{0}$ ile $\operatorname{div} \operatorname{curl} \mathbf{F} = 0$ kurallarını (@prop:curl-grad-zero, @prop:div-curl-zero) bilmeniz gerekir. A1'den işaretli hacim olarak determinantı (@def:determinant, @thm:det-volume) bilmeniz gerekir.
