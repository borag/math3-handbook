---
title: "Notlar"
source: content/A10-homological-algebra/05-ext-tor/notes.md
source_hash: "d2005843"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarih

Hilbert syzygy teoremini 1890'da, formların idealleri ve değişmezleri üzerine makalesinde ispatladı [@hilbert1890]. @eq:exto-hilbert-series içindeki seri onun adını taşır. Künneth, manifoldların bir çarpımının Betti sayılarını 1923'te [@kunneth1923], burulmasını 1924'te buldu [@kunneth1924]. Baer, değişmeli grupların genişlemelerinin sınıflarını ve toplamlarını 1934'te inceledi [@baer1934].

Eilenberg ve Mac Lane 1942'de topolojiyi ve genişlemeleri bir araya getirdi. $\operatorname{Ext}$ grubuna adını verdiler ve kohomoloji için evrensel katsayı teoremini ispatladılar [@eilenbergmaclane1942]. Cartan ve Eilenberg'in kitabı iki funktörü de herhangi bir halka üzerinde türetilmiş funktör yaptı; bir polinom halkasının global boyutu da oradadır [@cartaneilenberg1956]. Yoneda, $\operatorname{Ext}^n$'yi çözülümsüz betimledi [@yoneda1954]. @sec:exto-koszul kısmındaki kompleks adını Koszul'un Lie cebirleri üzerine çalışmasından alır [@koszul1950]; @thm:exto-cyclic-test ise Auslander'indir [@auslander1955]. Ayrıca [@weibel1999]'a bakın.

## Buradan nereye

Bölüm 6, $R = \mathbb{Z}[G]$ alır; Bölüm 7 zarf cebirlerini alır. Orada $\operatorname{Ext}^1$ ve $\operatorname{Ext}^2$, grupların ve cebirlerin genişlemelerini sınıflandırır. Bölüm 8, her halka değişimi için bir spektral dizi verir. Bölüm 12'de $\operatorname{Ext}^n(A, B)$'nin bir elemanı bir $A \to B[n]$ morfizması olur ve Yoneda çarpımı bir bileşke olur. Koszul kompleksi, homolojisinin bir modülün derinliğini ölçtüğü değişmeli cebirde geri döner.

Mathlib'de [@mathlib2026] `CategoryTheory.Abelian.Ext`, her Abel kategorisinde, türetilmiş kategorideki morfizmalarla tanımlanır; `CategoryTheory.ShortComplex.ShortExact.extClass` ise bir genişlemenin sınıfıdır.

## Başka kitaplar {#sec:exto-other-books}

Weibel'in kitabında [@weibel1994, Bölüm 3 ve 4] bu teoremlerin hepsi vardır. Mac Lane [@maclane1963, Bölüm III] genişlemelerle başlar ve uzun genişlemelerin işaretlerini özenle işler. Eisenbud [@eisenbud1995] serbest çözülümleri geometriye uygular.

Önce sınıfın işaretini karşılaştırın. Birçok kitap işaretsiz kozincirler kullanır. Onların bir genişleme için koçevrimi $-h$ değil, @lem:exto-class lemmasındaki $h$'dir ve uzunluğu $n$ olan genişlemeler için fark, @eq:exto-epsilon içindeki $\varepsilon_n$ işaretidir.
