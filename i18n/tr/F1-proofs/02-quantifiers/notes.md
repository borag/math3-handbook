---
title: Notlar
source: content/F1-proofs/02-quantifiers/notes.md
source_hash: "2a9a091d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Aristoteles'ten on dokuzuncu yüzyılın ortasına kadar mantık, “bütün insanlar ölümlüdür” ve “bazı insanlar Yunanlıdır” gibi cümleleri biliyordu. Ama harflerle yazılmış bir yüklemin önüne konan bir niceleyici için simgesi yoktu. Gottlob Frege 1879'da ilk tam sistemi verdi [@frege1879]. Gösterimi, herhangi bir formülün önüne, başka bir niceleyicinin içinde de olsa, “her $x$ için” diyebiliyordu ve onunla akıl yürütmek için kuralları yazdı. İki boyutlu gösterimi basması zor bir gösterimdi ve o zaman onu az kişi okudu.

Charles S. Peirce 1885'te aynı fikre başka bir gösterimle ulaştı [@peirce1885]. “Niceleyici” sözcüğünü kullandı. “Her” için bir $\Pi$ çarpımını, “vardır” için bütün nesneler üzerinden bir $\Sigma$ toplamını yazdı. Bunlar @sec:for-all-there-exists kısmındaki uzun “ve” ile uzun “veya”dır. Boole cebirinde bir çarpım her çarpan doğru olduğunda doğrudur, bir toplam ise en az bir terim doğru olduğunda doğrudur. “Vardır” için ters yazılmış E, sonraki on yıllarda kullanıma girdi. Gerhard Gentzen 1935'te, her niceleyici için ispat kurallarını veren bir makalede, “her” için baş aşağı A'yı ekledi [@gentzen1935]. @sec:for-all-there-exists kısmındaki kurallar, $\forall$ için keyfî bir nesne almak ve $\exists$ için bir tanık vermektir. Bunlar onun doğal çıkarım kurallarıdır ve Lean'in kullandığı kurallar da bunlardır.

$\varepsilon$ ve $N$ ile verilen limit tanımı, on dokuzuncu yüzyıl analizcilerinin çalışmalarından doğdu. “Her” ve “vardır” ifadelerinin yanlış sırada kullanıldığı önermelerin yanlış teoremler verdiğini gördüler. N1 bu hikâyeyi kaynaklarıyla anlatır.

## Buradan nereye

Bölüm 3, niceleyicili önermeleri bu bölümün yöntemleriyle ispatlar: “her” için keyfî bir nesne, “vardır” için bir tanık ve “her”e karşı bir karşı örnek. Bölüm 4, doğruluk kümelerini kümelere dönüştürür ve ailelerin birleşimleri ile kesişimleri için yasaları yer değiştirme kuralından gelir. Bölüm 5 ve 6, bire bir ve örten fonksiyonları ve bağıntıları, her biri iki niceleyiciyle tanımlar. N1 Bölüm 2, limitleri üç niceleyiciyle tanımlar ve ispatları @sec:nested-quantifiers kısmındaki oyunun kazanma kurallarıdır. Bir mantık dersi, niceleyicili formülleri kendi başlarına birer nesne olarak inceler; örneğin [@enderton2001, Bölüm 2].

## Başka kitaplar

[@velleman2019, Bölüm 2], niceleyicileri, İngilizce cümlelerin çevirisi üzerine birçok alıştırmayla ele alır ve Bölüm 3'ü, bir ispatın önermesinin niceleyicilerini nasıl izlediğini gösterir. [@hammack2018, Bölüm 2], doğruluk kümeleriyle kısa bir anlatım verir. [@macbeth2023], niceleyicili ispatları ilk bölümlerinden başlayarak Lean ile yazar.
