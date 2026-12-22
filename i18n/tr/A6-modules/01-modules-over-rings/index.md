---
title: Bir halka üzerinde modüller
source: content/A6-modules/01-modules-over-rings/index.md
source_hash: "a542c2af"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@fig:lmod-opening içindeki resimde dört modül yan yana duruyor. $\mathbb{Z}/12$ saati, $\mathbb{Z}$ üzerinde bir modüldür: $n$ tam sayısı bir noktayı $n$ adım hareket ettirir. $k^2$ düzlemi ve bir $A$ matrisi, $k[x]$ üzerinde bir modüldür: bir $f$ polinomu $f(A)$ olarak etki eder. $k^2$ sütunları, bütün $2 \times 2$ matrislerin oluşturduğu $M_2(k)$ halkası üzerinde bir modüldür. Kuaterniyonlar ise $\mathbb{R}^4$ üzerinde soldan çarpmayla etki eder. A4 ilk ikisini ele aldı, çünkü $\mathbb{Z}$ ve $k[x]$ değişmelidir. Son ikisi için $rs \neq sr$ olan bir halka gerekir ve onlar da ilk ikisi kadar doğaldır.

::: figure fig:lmod-opening {fig=a6-lmod-opening width=0.95}
Dört modül. Soldan sağa: saat olarak $\mathbb{Z}/12$, burada $5$ beş adım olarak etki eder. $\mathbb{Q}^2$ düzlemi ve $\operatorname{diag}(1, 2)$ matrisi, bu matris iki ekseni korur ve $(1, 1)$ vektörünü $(1, 2)$'ye çevirir. $k^2$ sütunları ve $M_2(k)$ içindeki $E_{12}$ matrisi, bu matris $e_2$'yi $e_1$'e, $e_1$'i $0$'a gönderir. $\mathbb{R}^4$ üzerinde etki eden kuaterniyonlar, burada $i$ için $1 \mapsto i \mapsto -1$ ve $j \mapsto k \mapsto -j$ olur.
:::

Bu bölüm herhangi bir halka üzerinde modülleri tanımlar ve A4'ün hangi olgularının geçerli kaldığını kontrol eder. Önce değişmeli gruplarla, tek matrisli bir vektör uzayıyla ve birbiriyle değişmeli iki matrisli bir vektör uzayıyla başlar. Sonra matris halkalarına, $k[G]$ grup cebirlerine, kuaterniyonlara ve Weyl cebirine geçer. Böyle bir halka üzerindeki modülün bir yanı vardır ve $R^{\mathrm{op}}$ karşıt halkası sol ve sağ modüller arasında geçiş sağlar. Bir modülün endomorfizma halkası çarpımların sırasını tersine çevirir, serbest bir modülü matrislere dönüştürür ve direkt toplam terimlerini idempotent elemanları aracılığıyla bulur. Sadaklar, modülleri vektör uzaylarının ve matrislerin resimleri olan halkalar verir. Bölüm bir sürprizle biter: sayılabilir tabanlı bir vektör uzayının endomorfizma halkası üzerinde $R \cong R^2$ olur, yani bir serbest modülün rankı olmayabilir. Kısa bir Go paketi bir matris listesinin komütantını hesaplar ve sonlu bir modülün alt modüllerini listeler, sonraki bölümler de bu paketi kullanır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- küçük bir değişmeli grup üzerindeki, tek matrisli bir vektör uzayı üzerindeki ve birbiriyle değişmeli iki matrisli bir vektör uzayı üzerindeki modül yapılarını vermek ve alt modüllerini listelemek;
- verilen bir etkinin sol modül mü, sağ modül mü, yoksa çift modül mü olduğunu kontrol etmek ve sağ $R$-modüller ile sol $R^{\mathrm{op}}$-modüller arasında geçiş yapmak;
- A4'ün hangi sonuçlarının her halka üzerinde geçerli olduğunu söylemek ve $\operatorname{Hom}_R(M, N)$'nin bir modül olmadığı ve $rM$'nin bir alt modül olmadığı örnekleri vermek;
- küçük modüller için $\operatorname{End}_R(M)$'yi hesaplamak, $\operatorname{End}_R(R) \cong R^{\mathrm{op}}$ ve $\operatorname{End}_R(R^n) \cong M_n(R^{\mathrm{op}})$ olduğunu ispatlamak ve idempotent elemanlardan direkt toplam terimlerini bulmak;
- bir sadağın temsilini yol cebiri üzerinde bir modül olarak tanımlamak ve tek oklu bir temsili rank yardımıyla parçalara ayırmak;
- bir bölme halkasına dönüşümü olan bir halkanın değişmez taban sayısına sahip olduğunu ispatlamak ve sayılabilir boyutlu bir uzayın endomorfizma halkası için $R \cong R^2$ izomorfizmasını yazmak.

## Ön koşullar

A4'ten [[ring|halkaları]], [[ideal|idealleri]] ve bir halkanın merkezini (Bölüm 1) ve maksimal idealleri (Bölüm 2) bilmeniz gerekir. Değişmeli bir halka üzerindeki [[module|modüller]] üzerine Bölüm 8'in tamamını da bilmeniz gerekir: [[submodule|alt modüller]], [[quotient-module|bölüm modülleri]], [[module-homomorphism|homomorfizmalar]], [[module-direct-sum|direkt toplamlar]] ve [[free-module|serbest modüller]]. A4, Bölüm 10'dan ya da A2, Bölüm 7'den bir matrisin $V_A$ modülünü bilmeniz gerekir. A3'ten grupları ve grup etkilerini (Bölüm 4) bilmeniz gerekir. A1'den matrisleri, rankı ve değişim lemmasını bilmeniz gerekir.
