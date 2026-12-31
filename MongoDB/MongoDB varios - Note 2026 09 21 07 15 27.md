# MongoDB varios - Note 2026 09 21 07 15 27

```javascript
// * buscar un array que tenga mas de 1 elemento.
{$expr:{$gt:[{$size:'$receptoresNames'},1]}}
```

```
//quiero ver documentos que tengan valores en los campos {mensajes_update_receptor}  o {mensajes_update_emisor}
{$or:[{mensajes_update_receptor:{$exists:true,$ne:null}},{mensajes_update_emisor:{$exists:true,$ne:null}}]}
```

 