---
title: Modüller ve homomorfizmaları
source: content/A4-rings/08-modules/index.md
source_hash: "b172fb7d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Önceki ciltlerdeki üç yapı birbirine benzer. Bir $F$ cismi üzerindeki vektör uzayında bir toplam ve $F$'nin elemanlarıyla bir çarpım vardır. Değişmeli bir grupta bir toplam vardır ve bir $n$ tam sayısı ona $na = a + \dots + a$ ile etki eder. Bir $V$ uzayındaki doğrusal operatör $T$, $V$'yi her $f$ polinomunun $f \cdot v = f(T) v$ ile etki ettiği bir uzay yapar. Her durumda değişmeli bir gruba değişmeli bir halka etki eder: $F$ cismi, $\mathbb{Z}$ halkası ya da $F[x]$ halkası. @fig:modh-opening içindeki resim üçünü yan yana gösteriyor.

::: figure fig:modh-opening {fig=a4-modh-opening width=0.95}
Üç biçimde tek bir fikir. Solda: $\mathbb{R}$ üzerinde modül olarak $\mathbb{R}^2$ düzlemi, bir $v$ vektörü ve onun katı $2v$ ile. Ortada: $\mathbb{Z}$ üzerinde modül olarak $\mathbb{Z}/6$ grubu; burada $2$, ikiyle çarparak etki eder. Sağda: $\mathbb{R}[x]$ üzerinde modül olarak düzlem; burada $x$, bir dik açılık $T$ dönmesiyle etki eder.
:::

Değişmeli bir $R$ halkası üzerinde bir modül, $R$'nin elemanlarıyla bir vektör uzayının kurallarına uyan bir çarpımı olan değişmeli bir gruptur. Modüller teorisi bir önermeyi bir kez ispatlar ve onu vektör uzayları, değişmeli gruplar ve operatörler için elde eder. A2, A3 ve Bölüm 2'deki izomorfizma teoremleri tek bir teorem olur. A2'deki $F[x]$ üzerinde matrisler için Smith biçimi ile A3'teki $\mathbb{Z}$ üzerinde matrisler için Smith biçimi, Bölüm 9'da tek bir algoritma olur.

Bu bölüm dili kurar. Modülleri, alt modülleri, bölüm modüllerini ve homomorfizmaları tanımlar ve izomorfizma teoremlerini ispatlar. Direkt toplamları, serbest modülleri ve rankı, tam dizileri ve bunların ne zaman parçalandığını, ayrıca burulmayı inceler. Sunumlarla biter: üreteçler ve bağıntılarla, bir matris olarak verilen bir modül. Bir Go paketi, $\mathbb{Z}$ üzerindeki bir modülün mertebesini matrisinden bulur.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- vektör uzaylarını, değişmeli grupları, idealleri, bölüm halkalarını ve bir operatörün $V_T$ modülünü modül olarak tanımak;
- bir alt kümenin alt modül olup olmadığını ve bir dönüşümün homomorfizma olup olmadığını test etmek ve bölüm modülleri kurmak;
- modüller için izomorfizma teoremlerini ispatlamak ve kullanmak;
- küçük durumlarda $\operatorname{Hom}_R(M, N)$ değerini hesaplamak, örneğin $\operatorname{Hom}_{\mathbb{Z}}(\mathbb{Z}/m, \mathbb{Z}/n) \cong \mathbb{Z}/\gcd(m, n)$;
- iç direkt toplamı dış direkt toplamdan ayırmak ve bir alt modülün direkt toplam terimi olup olmadığına karar vermek;
- serbest modüllerle ve tabanlarla çalışmak, rankın iyi tanımlı olduğunu ispatlamak ve $\mathbb{Q}$'nün $\mathbb{Z}$ üzerinde serbest olmadığını göstermek;
- kısa bir tam dizinin parçalanıp parçalanmadığına karar vermek;
- bir tamlık bölgesi üzerindeki bir modülün burulma alt modülünü bulmak;
- bir modülü üreteçler ve bağıntılarla yazmak ve $\mathbb{Z}$ üzerindeki bir modülün mertebesini matrisinden hesaplamak.

## Ön koşullar

Bölüm 1 ile 2'den [[commutative-ring|değişmeli halkalar]], [[ideal|idealler]], [[ring-homomorphism|halka homomorfizmaları]], [[quotient-ring|bölüm halkaları]], [[maximal-ideal|maksimal idealler]] ve sıfırdan farklı bir halkanın bir maksimal ideali olduğu bilgisi gerekir. Bölüm 3'ten [[integral-domain|tamlık bölgeleri]] gerekir. A1'den [[vector-space|vektör uzayları]], [[linear-map|doğrusal dönüşümler]], [[basis|tabanlar]], [[dimension|boyut]], [[matrix|matrisler]] ve [[determinant|determinantlar]] gerekir. A2'den [[quotient-space|bölüm uzayları]], [[exact-sequence|tam diziler]] (Bölüm 2) ve [[module-of-operator|operatörün modülü]] (Bölüm 7) gerekir. A3'ten [[abelian-group|değişmeli gruplar]], [[quotient-group|bölüm grupları]], gruplar için izomorfizma teoremleri (Bölüm 3), [[free-abelian-group|serbest Abel grupları]] ve [[torsion-subgroup|burulma alt grubu]] (Bölüm 8) gerekir.
