---
title: Aralık büyütmeyle PCP teoremi
source: content/D14-computational-complexity/11-pcp-theorem/index.md
source_hash: "ab0d9717"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir milyon satırlık bir ispatı hakem olarak incelemeniz gerekiyor ve yalnızca on satırını okuyabilirsiniz. Bir satır yanlışsa onu bulamazsınız. Şimdi yazar ispatı, sizin seçtiğiniz yeni bir biçimde yeniden yazmak zorunda olsun. Bu biçimde yanlış bir iddia, yazar ne yazarsa yazsın, bütün yerlerin sabit bir oranında hata verir. O zaman on satır şüphelenmeye, birkaç yüz satır emin olmaya yeter. @fig:pcpg-spread iki ispatı gösterir.

::: figure fig:pcpg-spread {fig=d14-pcpg-spread width=1}
Yanlış bir iddianın, $400$ hücre olarak çizilmiş iki ispatı. Koyu bir hücre bir hatadır; bir halka, okurun baktığı bir yeri işaretler.
:::

PCP teoremi, $\mathrm{NP}$ içindeki bir küme için her sertifikanın böyle bir biçimde yazılabileceğini ve polinom zamanlı bir makinenin okunacak yerleri bulduğunu söyler. “PCP”, *probabilistically checkable proof* (olasılıksal olarak kontrol edilebilen ispat) sözünün kısaltmasıdır. Teoremi I. Dinur'un yöntemiyle [@dinur2007] ispatlıyoruz. Yöntemin bir turu hataların oranını iki katına çıkarır ve ispatı sabit bir çarpanla uzatır. Logaritmik sayıda tur, bir hatadan her yerdeki hatalara götürür.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir ispatın sabit sayıda harfini okuyan bir doğrulayıcıyı tanımlamak ve onu kısıt sağlama problemleri için bir aralığa çevirmek;
- bir problemi bir kısıt çizgesine dönüştürmek ve bu çizgeyi, sınırlı bir kayıpla, düzenli ve genişletici yapmak;
- aralığı çizge üzerindeki yürüyüşlerle büyütmek ve sınırı bir ikinci momentle ispatlamak;
- bir fonksiyonun doğrusal olup olmadığını üç soruyla test etmek ve reddetme olasılığını Fourier katsayılarından hesaplamak;
- ikinci dereceden denklemlerden oluşan bir sistemi, üstel uzunlukta bir ispatın sekiz bitiyle kontrol etmek;
- büyük bir alfabeyi sabit bir alfabeye geri indirmek, PCP teoremini ispatlamak ve $3$-CNF formülleri için bir aralık elde etmek.

## Ön koşullar

D12 Algoritmalar cildinden $\mathrm{NP}$ ve indirgemeleri gerekir: @def:npc-class-np, @def:npc-complete, @thm:ckl-three-sat ve @thm:ckl-colouring. Bu kitaptan genişletici çizgeler (@sec:bppr-walks, @sec:bppr-expanders ve @sec:bppr-gabber-galil) ve Boole devreleri (@sec:ckts-classes) gerekir. Doğrusal cebirden ortonormal tabanlar (@prop:orth-parseval), olasılıktan birleşim sınırı ve Chebyshev eşitsizliği (@thm:union-bound, @thm:chebyshev-inequality) gerekir.
