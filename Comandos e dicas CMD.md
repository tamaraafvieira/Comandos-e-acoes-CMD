# Pequenos códigos e dicas de CMD

# Pastas do Windows

### Adicionando sufixo em pastas via CMD
```md
for /d %D in (*) do ren "%D" "%D_MIGRADO_"
Antes: Teste 1 
Depois: Teste 1_MIGRADO_
Reverter:
cmd /v:on /c "for /d %D in (*_MIGRADO_) do (set "velho=%D" & set "novo=!velho:_MIGRADO_=!" & ren "!velho!" "!novo!")"
```
### Adicionando prefixo em pastas via CMD:
```md
for /d %D in (*) do ren "%D" "_MIGRADO_%D"
Antes: Teste 1 
Depois: _MIGRADO_Teste 1
Reverter: é o mesmo comando do sufixo, pois ele entende exatamente os caracteres a serem removidos.
cmd /v:on /c "for /d %D in (_MIGRADO_*) do (set "velho=%D" & set "novo=!velho:_MIGRADO_=!" & ren "!velho!" "!novo!")"
```
