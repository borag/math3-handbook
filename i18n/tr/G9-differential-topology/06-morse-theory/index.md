---
title: Morse teorisi
source: content/G9-differential-topology/06-morse-theory/index.md
source_hash: "def82fd3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Boş bir tankın içindeki masanın üzerinde bir halka dik duruyor. İçeriye yavaşça su doluyor ve siz her anda halkanın yalnızca su altında kalan parçasına bakıyorsunuz. Zamanın büyük bölümünde bu parça, biçimi değişmeden büyür. @fig:mrse-opening içindeki gibi, dört anda, yalnızca bu dört anda, ona bir şey olur. Böyle bir an listesinden bir manifold hakkında ne kadar şey bilebilirsiniz?

::: figure fig:mrse-opening {fig=g9-mrse-opening width=1.0}
Suyun beş düzeyinde bir simit ve yüksekliğin dört kritik noktası. Su altındaki parça önce bir disk, sonra bir dairesel halka, sonra delikli bir simit, en sonunda da simidin tamamıdır. (c) resminde seviye eğrisinin bir çift noktası vardır. İçi boş noktalar, görmediğimiz tarafta bulunur.
:::

Bu bölüm soruyu, herhangi bir manifold üzerinde kritik noktaları yozlaşmamış olan bir fonksiyon için yanıtlar. Kritik değerlerin arasında biçim aynı kalır, bir kritik noktada ise bir hücre yapıştırılır. Böylece kritik noktaların bir listesi bir hücre kompleksi, homoloji için sınırlar ve bazı durumlarda homolojinin kendisini verir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir manifold üzerindeki bir fonksiyonun kritik noktalarını bulmak, bunların yozlaşmamış olup olmadığına karar vermek ve indekslerini hesaplamak;
- bir fonksiyonu, kritik değerleri birbirinden farklı bir Morse fonksiyonu olacak şekilde biraz değiştirmek;
- iki alt düzey manifoldunu gradyan benzeri bir alanın akışıyla karşılaştırmak;
- bir kritik noktadaki değişimi bir hücrenin yapıştırılması olarak betimlemek ve bir Morse fonksiyonundan sonlu bir hücre kompleksi kurmak;
- Morse eşitsizliklerini iki yönde de kullanmak: homolojiyi sınırlamak ve kritik noktaların sayısını sınırlamak için;
- projektif uzayların, $SO(3)$'ün ve küre demetlerinin homolojisini tek bir fonksiyondan hesaplamak;
- bir ızgara üzerindeki bir fonksiyonun yerine ayrık bir gradyan koymak ve homolojiyi kritik hücrelerden hesaplamak.

## Ön koşullar

Bölüm 1'den Sard teoremi (@thm:msrd-morse-sard), alt düzey kümeleri (@prop:msrd-sublevel) ve bir manifoldun kapalı gömmesi (@thm:msrd-whitney) gerekir. Bölüm 5'ten bir sınırın yakası (@thm:tubn-collar), manifoldların yapıştırılması (@prop:tubn-gluing) ve bir manifoldun çiftlenmişi (@def:tubn-double) gerekir. G4'ten akışlar (@thm:vff-fundamental-flows), [[smooth-partition-of-unity|birimin ayrışımları]] ve [[exhaustion-function|tüketme fonksiyonları]] gerekir. G5'ten [[cell-attachment|yapıştırılmış hücreler]], [[cellular-approximation-theorem|hücresel yaklaşım]] (@thm:cell-approximation) ile birlikte [[cw-complex|CW kompleksleri]] ve hücresel homoloji (@thm:cell-cellular-singular) gerekir. Kuadratik formlar için eylemsizlik yasası @thm:form-sylvester ile verilir.
