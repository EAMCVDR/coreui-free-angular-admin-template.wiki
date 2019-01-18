# Header 1
## Header 2
### Header 3
#### Header 4
##### Header 5
###### Header 6
Texto normal
**Negrita**
__Negrita__
*Cursiva*
_Cursiva_
`Código inline`
~~Texto tachado~~
* lista 1

- lista 2

[ ] Item incompleto
[x] Item completo

### Lista de tareas
- [ ] Item incompleto
- [x] Item completo

| Tabla: | Columnas |
| - | - |
| celdas | celdas |

Texto normal [Texto con hipervínculo][asdf]
Texto normal [asdf]
[Hipervínculo](https://facebook.com)


[asdf]: <https://youtube.com>

[//]: # (Comentario de línea
o de bloque)

> The overriding design goal for Markdown's
> formatting syntax is to make it as readable
> as possible. The idea is that a
> Markdown-formatted document should be
> publishable as-is, as plain text, without
> looking like it's been marked up with tags
> or formatting instructions.

### Formato para código, etc.
```sh
$ cd dillinger
$ npm install -d
$ node app
```

```typescript
const y = 2; x = 3;
const z: string = x > y ? 'Hola Mundo!' : 'Error en la asignación'
console.log(x);
```