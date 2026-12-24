---
title: "Tam ayrık değerleme halkaları"
source: content/T5-local-fields/04-complete-dvrs/index.md
source_hash: "90bf5e5f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$6$'nın art arda alınan her beşinci kuvveti $\mathbb{Z}_5$'te $1$'e bir öncekinden daha yakındır. @fig:lcdv-opening, $1$, $6$, $6^5$, $6^{25}$, $6^{125}$ sayılarını $\mathbb{Z}_5$'te $1$'in çevresindeki disklerde gösterir.

::: figure fig:lcdv-opening {fig=t5-lcdv-opening width=0.95}
$n = 0, \dots, 5$ için $1 + 5^n\mathbb{Z}_5$ diskleri, iç içe çerçeveler olarak çizilmiş. $n = 0, 1, 2, 3$ için $6^{5^n}$ sayısı $n + 1$ düzeyindeki disktedir ve sonrakinde değildir.
:::

$p$-inci kuvvet almak düzeyler üzerinde $p$ ile çarpma gibi etki eder. Bir logaritma da bunu yapardı: $1$'e yakın birimlerin grubunu toplamsal bir gruba dönüştürür. Bu logaritmayı kuruyor ve onunla, karakteristiği $0$ olan her yerel cisim için $K^\times$ grubunun yapısını buluyoruz. $p$ karakteristiğinde logaritma yoktur ve grup farklıdır.

İkinci konu basamakların seçimidir. $\mathbb{Z}_p$'nin alışılmış $0, 1, \dots, p - 1$ basamakları ne toplamı ne de çarpımı korur. Çarpımı koruyan daha iyi bir seçim vardır ve bu seçim biriciktir. $K$ ile kalan sınıfı cisminin karakteristikleri aynıysa ikisini de koruyan basamaklar seçebiliriz ve o zaman $K$ bir Laurent serileri cismidir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir modülün $\pi$ modülündeki üreteçlerini modülün üreteçlerine yükseltmek ve tamlığın neden gerektiğini söylemek;
- sonlu bir cismin bir elemanının Teichmüller temsilcisini hesaplamak ve $K$ ile $k$'nin karakteristikleri aynı olduğunda bir temsilciler cismi bulmak;
- $U_K^{(n)}$ birim gruplarını ve $p$-inci kuvvetin onlar üzerindeki etkisini betimlemek;
- $p$-adik logaritmaları ve üstel fonksiyon değerlerini, doğruluğu ispatlanmış sayıda basamakla hesaplamak;
- her iki karakteristikte $K^\times$'i bilinen grupların bir çarpımı olarak yazmak ve $m$-inci kuvvetler modülündeki sınıfları saymak;
- bütün yerel cisimleri listelemek.

## Ön koşullar

Bölüm 1'den [[valuation-ring|değerleme halkası]] $\mathcal{O}_K$ ve onun $k$ kalan sınıfı cismi gerekir. Bölüm 2'den seriler (@prop:lcmp-series), bir [[uniformizer|yerel üretece]] göre açılımlar (@thm:lcmp-expansion) ve $U_K^{(n)}$ grupları (@eq:lcmp-unit-groups) gerekir. Bölüm 3'ten Newton yöntemi (@prop:lhen-newton), mertebesi $p$ ile aralarında asal olan birim kökler (@prop:lhen-roots-of-unity) ve $1$'e yakın elemanların $m$-inci kuvvet olduğu (@prop:lhen-powers) gerekir. A4'ten bir esas ideal bölgesi üzerindeki sonlu üreteçli modüllerin yapısı (@cor:snf-torsion-split) gerekir.

Bu bölümde, başka türlü söylemedikçe, $K$ ayrık bir değerleme için tam olan bir cisimdir. Normalleştirilmiş değerleme için $v_K$, bir yerel üreteç için $\pi$ yazıyoruz ve $k = \mathcal{O}_K/\pi\mathcal{O}_K$'dir. $k$'nin karakteristiği $p > 0$ ise $e_K = v_K(p)$ *mutlak dallanma indeksidir*. $K$'nin karakteristiği $0$ ise bu bir pozitif tam sayıdır, $K$'nin karakteristiği $p$ ise $\infty$'dur. $\mathbb{Q}_p$ için $1$'dir. Bölüm 2'deki gibi, bir yerel cismin kalan sınıfı cismi sonludur ve $q$ onun elemanlarının sayısıdır.
