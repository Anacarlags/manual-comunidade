Manual da Comunidade GitHub for Women

Bem-vinda! Este é um projeto de documentação feito apenas com arquivos Markdown
(`.md`). 


## Conteúdo
- [Sobre a comunidade](sobre.md)
- [Perguntas frequentes](faq.md)
- [Contato](contato.md)
- [Código de conduta](codigo-de-conduta.md)

## Licença
Este exercício usa a licença [NOME DA LICENÇA, ex: CC BY 4.0] porque [MOTIVO, ex: é um projeto de documentação e permite compartilhamento com atribuição].
```[cite: 1, 2]

Depois, salve, faça o commit dessa alteração e envie para o GitHub[cite: 1]:
```bash
git add README.md
git commit -m "Documenta a licença do projeto"
git push
```[cite: 1]

### 2. Testar o Clone em outra pasta (Passo 8)
No seu terminal, saia da pasta do projeto para testar se outra pessoa conseguiria baixar tudo normalmente[cite: 1]:

```bash
cd ..
git clone https://github.com/Anacarlags/manual-comunidade.git manual-comunidade-teste
cd manual-comunidade-teste
git log --oneline
```[cite: 1]

Se os seus commits e arquivos aparecerem nessa pasta `manual-comunidade-teste`, **parabéns, a sua atividade está 100% concluída**[cite: 1]! Pode apagar essa pasta de teste depois[cite: 1].