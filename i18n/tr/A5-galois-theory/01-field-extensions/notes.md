---
title: Notlar
source: content/A5-galois-theory/01-field-extensions/notes.md
source_hash: "0774ba21"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Sayı cisimleri, cismin soyut kavramından önce ortaya çıktı. Dedekind, cisim için Körper sözcüğünü kullandı: dört işlem altında kapalı bir karmaşık sayı kümesi. 1877 tarihli makalesi, bugün İngilizce olarak [@dedekind1996] adıyla yayımlanmıştır. Bu makale, $\mathbb{Q}$ üzerinde sonlu dereceli cisimleri ve bunların içindeki tam sayıları inceler. Dedekind, cebirsel tam sayıların toplamlarının ve çarpımlarının yine cebirsel tam sayı olduğunu ispatladı. İspatın fikri @exr:fext-sum-module alıştırmasındaki fikirdir: bir elemanla çarpma altında kapalı olan sonlu üreteçli bir modül, o elemanın bir monik polinomu sağlamasını gerektirir.

Kronecker 1887'de [@kronecker1887] tersine bir görüş benimsedi. Bir polinomun kökünün karmaşık sayı olarak var olduğunu varsaymak istemedi. Bunun yerine, polinomlarla indirgenemez polinom modülünde hesap yaptı. Bu, @thm:fext-simple-structure ve @exr:fext-kronecker içindeki $K[x]/(m)$ yapısıdır. Bu yolla bir kök bir kalan sınıfı olur ve hangi karmaşık kök düşünülürse düşünülsün aynı kurallar geçerli kalır.

Steinitz soyut teoriyi 1910'da kurdu [@steinitz1910]. Onun cisimlerinin $\mathbb{C}$ içinde olması gerekmez ve asal karakteristikli olabilirler. Genişlemenin derecesini bir vektör uzayının boyutu olarak tanımladı ve kule yasasını bu biçimiyle ispatladı. Elemanları cebirsel ve aşkın olarak ayırdı ve cebirsel üzerinde cebirselin cebirsel olduğunu ispatladı. Ayrıca basit olan sonlu genişlemeleri karakterize etti. Bu sonuç @exr:fext-steinitz alıştırmasındadır.

Hermite 1873'te $e$ sayısının aşkın olduğunu ispatladı [@hermite1873]. Matematiğin başka bir yerinde ortaya çıkmış ve aşkın olduğu ispatlanmış ilk sayı buydu. Lindemann, Hermite'in yöntemini 1882'de $\pi$ için uyarladı [@lindemann1882]. Cetvel ve pergelle çizilebilen bir sayı cebirsel olduğundan, onun teoremi antik çağdan kalma, dairenin karesini alma sorununu sona erdirdi.

## Buradan nereye

Bölüm 2, bir polinomun bütün köklerini bir arada ekler ve parçalanma cisimlerini kurar. Bu bölümdeki Kronecker kurulumu bunun adımıdır. Bölüm 3, kule yasasını cetvel ve pergelle yapılan çizimlere uygular: çizilebilen her sayının $\mathbb{Q}$ üzerindeki derecesi 2'nin bir kuvvetidir, bu yüzden $\sqrt[3]{2}$ çizilemez. Bölüm 5, $\mathbb{F}_4$'ün burada kurulduğu gibi, her sonlu cismi $\mathbb{F}_p[x]/(m)$ olarak kurar. Bölüm 6, $\mathbb{Q}(\sqrt 2, \sqrt 3)$ ve $\mathbb{Q}(\sqrt[3]{2}, \omega)$ için bu bölümde bulunan ara cisimlerin, bu genişlemelerin bütün ara cisimleri olduğunu gösterir. Bölüm 11, aşkın elemanlara ve $\overline{\mathbb{Q}}$'ye geri döner. Norm ve iz, Galois gruplarını hesaplamaya yardım ettikleri Bölüm 10'da ve bir idealin normunun bir elemanın normunu genişlettiği cebirsel sayı teorisinde yeniden karşımıza çıkar.

`numfield` paketi bu cildin sonraki her bölümünde kullanılır. Mathlib'de [@mathlib2026] bir genişleme, `Algebra K L` ile verilen bir cisim çiftidir, bir ara cisim `IntermediateField K L` ile gösterilir, $K(S)$ cismi `IntermediateField.adjoin K S` ile, minimal polinom `minpoly K α` ile, derece ise `Module.finrank K L` ile gösterilir. Sonlu bir genişlemenin cebirsel olduğunu söyleyen teorem `Algebra.IsAlgebraic.of_finite` adını taşır. Norm ve iz ise `Algebra.norm K` ve `Algebra.trace K L` ile gösterilir.

## Başka kitaplar

[@dummitfoote2004, Bölüm 13], ilk iki kısmında aynı konuları ele alır: cisim genişlemeleri, $K(\alpha) \cong K[x]/(m_\alpha)$, kule yasası, cebirsel genişlemeler ve bileşik cisimler. Hemen ardından cetvel ve pergelle çizimler gelir. Kitabın Kısım 14.2'si norm ve izi alıştırmalarda işler. [@dedekind1996], Stillwell'in tarihe giriş yazısıyla birlikte, cebirsel sayı cisimleri üzerine hâlâ iyi bir ilk okumadır.
