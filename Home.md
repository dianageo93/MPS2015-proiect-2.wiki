# Design document for "The Starry Night"
## Authors:
* Mihai Varga - mihai.mv13@gmail.com - Tech lead (TL) - 342C5
* Georgiana Ciocirdel - geodiana93@gmail.com - Code writer, Art advisor (CW) - 342C5

Our version of "[The Starry Night](https://en.wikipedia.org/wiki/The_Starry_Night)" (very different from its original) was built from several [L-Systems](https://en.wikipedia.org/wiki/L-system). An L-System is basically a set of rules that define a grammar. By successively applying the grammar rules on first the base string and then on the resulting outputs, we were able to generate a rather simple, but yet nice image of a forest during the winter, with the moon and stars on a dark sky (yes, very romantic), with mountains in the distance and snowflakes in the air (quite cold, I know). We used different depths and line colors for the L-Systems in our picture and drew the final image on an HTML5 canvas, which we then filled gradiently to confer the image some depth. The objects are positioned randomly on the page (but within some limits defined by us) so each time you refresh the page, a new starry night is generated.

Here are some sample outputs:

![A starry night](https://scontent-fra3-1.xx.fbcdn.net/hphotos-xfa1/v/t1.0-9/996702_1003431109728215_8820240998240793244_n.jpg?oh=6a44a4d6910561f43ec3076267d6ea3c&oe=57468247)

![Another starry night](https://scontent-fra3-1.xx.fbcdn.net/hphotos-xfa1/v/t1.0-9/12510451_1003431106394882_4031745878186064053_n.jpg?oh=1218035fa79cbaa9f1b0a576496c3678&oe=57000BB1)