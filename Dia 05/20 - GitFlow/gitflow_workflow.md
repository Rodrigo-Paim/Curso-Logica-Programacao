# Gitflow Workflow

## 📌 Introdução
O **Gitflow** é um modelo de fluxo de trabalho (workflow) proposto para projetos que utilizam **Git**.  
Ele organiza o desenvolvimento de software em **ramificações bem definidas**, trazendo clareza para times que trabalham de forma colaborativa.

O Gitflow foi apresentado por Vincent Driessen em 2010 e se tornou uma das práticas mais conhecidas para gestão de branches em repositórios Git.

---

## 🧩 Estrutura de Branches

### Branches principais
1. **`main`** (ou `master`)
   - Contém o código em **produção**.
   - Sempre estável.

2. **`develop`**
   - Contém o código da próxima **release**.
   - Recebe as funcionalidades que já foram concluídas.

### Branches de suporte
1. **`feature`**
   - Usada para desenvolver **novas funcionalidades**.
   - Sempre criada a partir da branch `develop`.
   - Após finalizada, é integrada de volta na `develop`.

2. **`release`**
   - Usada para preparar uma nova versão do software.
   - Criada a partir da `develop`.
   - Permite ajustes finais antes de ir para produção.
   - Quando concluída, é mesclada em `main` e `develop`.

3. **`hotfix`**
   - Usada para corrigir problemas **críticos em produção**.
   - Criada a partir da `main`.
   - Após corrigida, é integrada em `main` e `develop`.

---

## 🚀 Fluxo do Gitflow

1. **Novo desenvolvimento**
   - Criar uma branch `feature/nome-da-feature` a partir de `develop`.
   - Implementar a feature.
   - Mesclar a feature de volta na `develop`.

2. **Preparando release**
   - Criar `release/x.y.z` a partir de `develop`.
   - Fazer ajustes, testes e documentação.
   - Mesclar em `main` e `develop`.

3. **Hotfix**
   - Criar `hotfix/x.y.z` a partir de `main`.
   - Corrigir o problema.
   - Mesclar em `main` e `develop`.

---

## 🔧 Exemplo de Comandos

### Criar uma nova feature
```bash
git checkout develop
git checkout -b feature/minha-feature
# ... desenvolvimento ...
git checkout develop
git merge feature/minha-feature
git branch -d feature/minha-feature
```

### Criar uma release
```bash
git checkout develop
git checkout -b release/1.0.0
# ... ajustes finais ...
git checkout main
git merge release/1.0.0
git checkout develop
git merge release/1.0.0
git branch -d release/1.0.0
```

### Criar um hotfix
```bash
git checkout main
git checkout -b hotfix/1.0.1
# ... correção ...
git checkout main
git merge hotfix/1.0.1
git checkout develop
git merge hotfix/1.0.1
git branch -d hotfix/1.0.1
```

---

## 📚 Vantagens
- Estrutura clara de branches.
- Separação entre desenvolvimento, preparação de release e produção.
- Facilita colaboração em equipes grandes.

## ⚠️ Desvantagens
- Pode ser **complexo** para times pequenos ou projetos simples.
- Exige **disciplina** na criação e encerramento das branches.

---

## ✅ Quando usar o Gitflow?
- Projetos com **ciclos de releases bem definidos**.
- Times de desenvolvimento **médios e grandes**.
- Projetos que exigem **manutenção de longo prazo**.

Para projetos menores, workflows mais simples (como **GitHub Flow**) podem ser mais indicados.

---

## 📌 Conclusão
O **Gitflow** é um dos workflows mais utilizados no mundo do desenvolvimento de software, trazendo organização e clareza no uso de branches.  
Apesar de sua complexidade em times pequenos, é extremamente útil em projetos de médio e grande porte.

