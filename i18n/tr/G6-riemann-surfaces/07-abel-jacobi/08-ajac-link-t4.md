---
title: "Bağlantı: bir eliptik eğrinin periyotları"
source: content/G6-riemann-surfaces/07-abel-jacobi/08-ajac-link-t4.md
source_hash: "716a3554"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım T4 okurları içindir. Cildin geri kalanı onu kullanmaz.

## Eliptik logaritma bir Abel-Jacobi dönüşümüdür {#sec:ajac-link-t4-periods link=T4}

$E$, $\mathbb{C}$ üzerinde, sonsuzdaki noktası $O$ ve değişmez diferansiyeli $\omega$ olan bir eliptik eğri olsun. Kafes biçiminde $\omega = dX/Y$ ile $Y^2 = 4X^3 - g_2 X - g_3$'tür. @ex:ajac-cubic içindeki gibi, $E(\mathbb{C})$ cinsi $1$ olan kompakt bir Riemann yüzeyidir ve $\omega$ onun holomorf diferansiyellerinin bir tabanıdır.

*Periyotlar.* T4, $\Lambda_E$ kümesini $E(\mathbb{C})$'deki, dört noktadan kaçınan kapalı yollarla tanımlar (@def:ctor-periods). Küçük disklerin içindeki bir homotopi, kapalı bir yolu sonlu sayıda noktadan uzaklaştırır ve holomorf bir diferansiyelin integralini değiştirmez. Demek ki $\Lambda_E$ bu bölümün $\Lambda$ periyot kafesidir ve $\mathbb{C}/\Lambda_E$, $E(\mathbb{C})$'nin Jacobi varyetesidir. $\Lambda_E$'nin $\operatorname{Im} \tau > 0$ olan bir $\omega_1, \omega_2$ tabanı için bir periyot matrisi $\tau = \omega_2/\omega_1$'dir.

*Dönüşüm.* Başlangıç noktası $O$ olan $A(P) = \int_O^P \omega$ Abel-Jacobi dönüşümü, $\wp$ ve $\wp'$ ile verilen parametrelendirmenin tersidir. Gerçek noktalar üzerinde, @sec:ctor-real içindeki eliptik logaritmadır.

*Grup işlemi.* Sonsuzdaki doğrudan farklı bir doğru $E$ ile, katlılıklarıyla sayıldığında, $P$, $Q$ ve $R$'de kesişsin (bunlardan biri $O$ olabilir). $\ell$, bu doğrunun denkleminin sonsuzdaki doğrunun denklemine oranı olsun. O zaman $\operatorname{div} \ell = P + Q + R - 3O$'dur ve @thm:ajac-abel, $A(P) + A(Q) + A(R) = 0$ verir. Demek ki $A$, bir doğru üzerindeki üç nokta için kuralı $\mathbb{C}/\Lambda_E$'deki toplamaya dönüştürür. $A$ birebir olduğundan (@thm:ajac-embedding) bu, kiriş-teğet kuralının $\mathbb{C}$ üzerinde birleşmeli olduğunun ikinci bir ispatıdır.

*Dönüşümler.* $f \colon E \to E'$, eliptik eğrilerin $f(O) = O'$ olan bir holomorf dönüşümü olsun. $\Omega(E)$'nin boyutu $1$ olduğundan, bir $\alpha \in \mathbb{C}$ için $f^* \omega' = \alpha \omega$'dır. $O$'dan $P$'ye bir yol boyunca integral almak $A'(f(P)) = \alpha \, A(P)$ verir. Demek ki $f$, @thm:ctor-maps teoreminin söylediği gibi, Jacobi varyeteleri üzerinde $\alpha$ ile çarpmadır ve grup işlemlerini korur.
