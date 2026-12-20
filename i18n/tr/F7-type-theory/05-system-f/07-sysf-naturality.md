---
title: "Bağlantı: doğallık"
source: content/F7-type-theory/05-system-f/07-sysf-naturality.md
source_hash: "39bb212d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kısım F6 ile buluşur. Listelerin bedava teoremini, bir doğal dönüşümün karesi olarak okur. Sonraki bölümler ona bağlı değildir.

## Bedava teoremler ve doğal dönüşümler {#sec:sysf-link-f6 link=F6}

F6'da bir $F$ funktörü nesnelere ve morfizmalara etki eder (@def:fnt-functor). Bir $\alpha \colon F \Rightarrow G$ doğal dönüşümü ise, her $f \colon X \to Y$ için $G(f) \circ \alpha_X = \alpha_Y \circ F(f)$ eşitliğini sağlayan $\alpha_X \colon F(X) \to G(X)$ morfizmalarından oluşan bir ailedir (@def:fnt-natural). Sonlu listeler bir $\mathrm{List} \colon \mathsf{Set} \to \mathsf{Set}$ funktörü verir: bir $S$ kümesini, $S$'nin elemanlarından oluşan sonlu listelerin kümesine, bir $f$ fonksiyonunu da $f$'yi listenin her elemanına uygulayan fonksiyona gönderir. Listelerin ters çevrilmesi, her $S$ kümesi üzerinde alındığında, bir $\mathrm{rev}_S$ ailesidir ve şu kare geçerlidir:
$$ \mathrm{List}(f) \circ \mathrm{rev}_S = \mathrm{rev}_T \circ \mathrm{List}(f) \qquad (f \colon S \to T) $$
çünkü her iki taraf da $[s_1, \dots, s_n]$ listesini $[f(s_n), \dots, f(s_1)]$ listesine gönderir. Demek ki $\mathrm{rev}$, $\mathrm{List}$'ten kendisine bir doğal dönüşüm olur.

@prop:sysf-map aynı kareyi F sisteminin içinde verir. $\mathrm{List}\,B$ tipi $\mathrm{List}(S)$'nin, $\mathrm{map}\,[B]\,[C]\,f$ terimi $\mathrm{List}(f)$'nin, $\forall X.\mathrm{List}\,X \to \mathrm{List}\,X$ tipindeki bir $r$ teriminin $r\,[B]$ örnekleri de bileşenlerin yerini tutar. Önerme, karenin her standart liste üzerinde, sonucun yeniden kurulmasına kadar değişmeli olduğunu söyler. @fig:sysf-free-theorem bu kareyi $\mathrm{rev}$ için çizer. Kümelerden farkı, karenin nereden geldiğidir. Kümelerde kareyi her aile için elle denetleriz ve $\mathrm{List}(S) \to \mathrm{List}(S)$ türündeki birçok fonksiyon ailesi doğal değildir: sayı listelerini sıralayıp diğer listeleri değiştirmeyen bir aile bu kareyi sağlamaz. F sisteminde ise parametriklik kareyi bu tipteki her terim için verir.

Kare, F sisteminin tamamı için $\mathsf{Set}$ içinde okunamaz, çünkü @thm:sysf-reynolds gereğince tiplerin orada modeli yoktur. $\forall X.F(X) \to G(X)$ tipindeki her terimin bir doğal dönüşüm verdiği çok biçimli tip modelleri başka kategorilerden kurulur ve bu cildin kapsamı dışındadır.
