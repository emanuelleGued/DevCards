# DevCards - Minicurso Git/GitHub

Mural colaborativo em que cada participante do minicurso adiciona o seu **card de perfil tech**. A ideia é praticar, do começo ao fim, o fluxo de trabalho usado em equipes de desenvolvimento: issue, branch, commit, push e Pull Request.

## Materiais

- [Slides do minicurso (Canva)](https://www.canva.com/design/DAGkSRP0LUI/ouSMNMFtEqKbuL_llIP_4w/edit?utm_content=DAGkSRP0LUI&utm_campaign=designshare&utm_medium=link2&utm_source=sharebutton)
- [Git na prática (Notion)](https://www.notion.so/Git-na-pr-tica-1c2acd2f0b358081a321ec87fc40edd1?source=copy_link)

## Estrutura do projeto

```
DevCards/
├── .githooks/        # hooks que impedem commit e push direto na main e na dev
├── .github/          # templates de issue e de Pull Request
└── src/
    ├── index.html    # o mural: é aqui que você adiciona o seu card
    └── style.css     # estilos da página (não precisa mexer)
```

Para ver o mural, abra o arquivo `src/index.html` no navegador.

## Regras do repositório

- **Ninguém faz commit nem push direto na `main` ou na `dev`.** Todo trabalho é feito em uma branch própria e entra na `dev` por Pull Request.
- A `main` e a `dev` são protegidas no GitHub: um push direto para elas é recusado.
- Altere apenas o seu card. Não modifique nem apague o card modelo nem os cards dos colegas.

## Passo a passo

### 1. Clone o repositório e ative os hooks

```bash
git clone https://github.com/emanuelleGued/DevCards.git
cd DevCards

# Ativa os hooks do projeto, que bloqueiam commit e push direto na main e na dev
git config core.hooksPath .githooks
```

### 2. Pegue a sua issue

1. Abra a aba **Issues** do repositório.
2. Encontre a issue com o seu nome, `[Feature] Adicionar card: [Seu Nome]`, ou crie uma usando o template **Nova Issue**.
3. Leia os critérios de aceite.
4. Atribua a issue a você em **Assignees**.

### 3. Crie a sua branch a partir da `dev`

```bash
# Vá para a dev e baixe as últimas alterações
git switch dev
git pull origin dev

# Crie a sua branch de trabalho (padrão: feat/add-card-seunome)
git switch -c feat/add-card-seunome
```

### 4. Adicione o seu card

1. Abra `src/index.html` no editor.
2. Encontre o comentário `<!-- ADICIONE SEU CARD ABAIXO DESTA LINHA -->`.
3. Cole o seu card **logo abaixo** desse comentário, ainda dentro da `<div class="container">`.
4. Troque os textos pelos seus dados.

Modelo do card (é o mesmo formato do card modelo, mas com a classe `card` e o ícone `fa-user`):

```html
<div class="card">
    <div class="card-header">
        <i class="fas fa-user"></i>
        <p>Seu Nome Completo</p>
    </div>
    <div class="info"><i class="fas fa-laptop-code"></i> Área Favorita: Backend</div>
    <div class="info"><i class="fas fa-code"></i> Linguagem: Java</div>
    <div class="info"><i class="fas fa-bullseye"></i> Meta: Full-Stack Dev</div>
    <div class="info"><i class="fas fa-star"></i> Projeto dos Sonhos: Um app de realidade aumentada</div>
    <div class="tag"><i class="fas fa-tag"></i> Disciplina</div>
</div>
```

| Campo | O que colocar |
| --- | --- |
| Nome | Seu nome completo |
| Área Favorita | Área tech de interesse (Frontend, Backend, Dados, Segurança...) |
| Linguagem | Sua linguagem de programação favorita |
| Meta | Seu objetivo profissional na tecnologia |
| Projeto dos Sonhos | Uma descrição curta do projeto que você gostaria de construir |
| Tag | Uma palavra que represente você |

Abra `src/index.html` no navegador para conferir se o card ficou certo. O contador no rodapé soma o seu card automaticamente.

### 5. Faça o commit e o push

```bash
# Confira o que mudou: deve aparecer só src/index.html
git status
git diff

# Adicione e faça um commit com mensagem semântica
git add src/index.html
git commit -m "feat: adiciona card de Seu Nome"

# Envie a sua branch para o GitHub
git push -u origin feat/add-card-seunome
```

### 6. Abra o Pull Request

1. No GitHub, clique em **Compare & pull request** (ou vá em **Pull requests > New pull request**).
2. Selecione:
   - **base:** `dev`
   - **compare:** `feat/add-card-seunome`
3. Preencha:
   - **Título:** `feat: adiciona card de Seu Nome`
   - **Descrição:** siga o template e inclua `Closes #NÚMERO_DA_ISSUE` para ligar o PR à sua issue.
4. Na aba **Files changed**, confira se o diff mostra apenas o seu card.
5. Clique em **Create pull request**.

### 7. Revisão e merge

- Se a revisão pedir ajustes, corrija na mesma branch, faça um novo commit e um novo push: o PR se atualiza sozinho.
- Se o GitHub avisar que há **conflito** (outra pessoa adicionou um card no mesmo lugar), atualize a sua branch com a `dev` e resolva:

```bash
git switch feat/add-card-seunome
git pull origin dev
# Resolva o conflito em src/index.html mantendo os dois cards, depois:
git add src/index.html
git commit
git push
```

- Depois do merge, atualize a sua `dev` local:

```bash
git switch dev
git pull origin dev
```

## Projeto final

Exemplo do mural com os cards de uma turma anterior:

<img width="820" height="789" alt="Mural DevCards com os cards de uma turma anterior" src="https://github.com/user-attachments/assets/d127a182-1e16-4961-8fb0-b17765c26b86" />
