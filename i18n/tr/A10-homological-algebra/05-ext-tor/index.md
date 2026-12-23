---
title: "Ext, Tor ve genişlemeler"
source: content/A10-homological-algebra/05-ext-tor/index.md
source_hash: "d0367a87"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Cebirin her yerinde iki funktör karşımıza çıkar: tensör çarpımı ve $\operatorname{Hom}$. Her biri bir kısa tam dizide bir şey yitirir. @fig:exto-opening içindeki resim, $0 \to \mathbb{Z} \xrightarrow{6} \mathbb{Z} \to \mathbb{Z}/6 \to 0$ dizisi ve $\mathbb{Z}/4$ grubu için iki kaybı da gösterir. Bu bölüm bu kayıpları, yani Tor ve Ext'i hesaplar ve neyi saydıklarını açıklar.

::: figure fig:exto-opening {fig=a10-exto-opening width=0.95}
İki kayıp. Solda: $\mathbb{Z}/4$ üzerinde $6$ ile çarpma; çekirdeği renklidir. Sağda: $g\colon \mathbb{Z}/4 \to \mathbb{Z}/6$ homomorfizmasının $\mathbb{Z}$'ye kaldırması yoktur, çünkü $4y = 0$, $y = 0$ olmasını zorunlu kılar.
:::

Tor burulmayı ölçer ve düzlüğü test eder. $\operatorname{Ext}^1$, verilen iki modülden bir modül kurmanın bütün yollarının grubudur; $\operatorname{Ext}^n$ aynı şeyi $n$ iç terimi olan tam diziler için yapar. İkisiyle birlikte, $n$ değişkenli bir polinom halkası üzerindeki her modülün, uzunluğu en çok $n$ olan bir çözülümü olduğunu ispatlar ve bir kompleksin yeni katsayılarla homolojisini buluruz.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- $\operatorname{Tor}$ ve $\operatorname{Ext}$'i iki değişkenden herhangi birinin çözülümünden hesaplamak ve sonlu üreteçli değişmeli gruplar için bütün grupları vermek;
- bir genişleme, onun $\operatorname{Ext}^1$ içindeki sınıfı ve bir koçevrim arasında geçiş yapmak ve iki genişlemeyi toplamak;
- $\operatorname{Ext}^n$'nin bir elemanını bir tam diziyle betimlemek ve ekleme yoluyla çarpmak;
- bir dizinin Koszul kompleksini yazmak ve onunla bir polinom halkası üzerinde hesap yapmak;
- bir polinom halkasının global boyutunu bulmak ve Hilbert syzygy teoremini ispatlamak;
- dereceli bir modülün Betti sayılarını ve Hilbert serisini minimal bir çözülümden okumak;
- evrensel katsayı teoremini ve Künneth teoremini kullanmak ve bunlarda neyin doğal olmadığını söylemek.

## Ön koşullar

Bölüm 1-4'ten, işaretleriyle birlikte [[hom-complex|Hom kompleksi]] ve [[tensor-product-of-complexes|komplekslerin tensör çarpımı]] ile bağlantı morfizması (@thm:lexh-long-exact, @prop:lexh-delta-formula) gerekir. Ayrıca projektif ve injektif çözülümler (@thm:resl-comparison, @thm:resl-horseshoe) ve boyut kaydırmayla birlikte türetilmiş funktörler (@thm:drvf-long-exact, @prop:drvf-shifting) gerekir. A6'dan modüllerin tensör çarpımını, [[flat-module|düz modülleri]] (@prop:injf-projective-flat) ve Baer ölçütünü (@thm:injf-baer) kullanırız.
