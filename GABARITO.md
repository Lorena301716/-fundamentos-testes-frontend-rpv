# 🐛 Caça aos Bugs — Guia do Instrutor (GABARITO)

> **ATENÇÃO:** Este arquivo contém todas as respostas. Não compartilhe com os alunos!

---

## Bug #1 — A Edição Zumbi (Mutação direta de estado)

**Arquivo:** `pages/index.js` — função `handleSalvarEdicao`

**Sintoma:** O aluno edita o título e salva, mas a tela não atualiza. Se adicionar uma nova tarefa, o título antigo aparece atualizado magicamente.

**Código Quebrado:**
```js
tarefas[index].titulo = editandoTexto;
setTarefas(tarefas); // mesma referência
```

**Correção:**
```js
const novasTarefas = tarefas.map((t) =>
  t.id === id ? { ...t, titulo: editandoTexto } : t
);
setTarefas(novasTarefas);
```

---

## Bug #2 — O Apagão Incorreto (Index como key)

**Arquivo:** `pages/index.js` — no JSX do `.map`

**Sintoma:** Ao excluir a primeira tarefa, a última desaparece visualmente e os dados ficam trocados.

**Código Quebrado:**
```jsx
<div key={index} ...>
```

**Correção:**
```jsx
<div key={tarefa.id} ...>
```

---

## Bug #3 — O Checkbox Contagioso (Toggle sem verificar ID)

**Arquivo:** `pages/index.js` — função `handleToggleConcluida`

**Sintoma:** Clicar em um checkbox marca TODAS as tarefas.

**Código Quebrado:**
```js
const novasTarefas = tarefas.map((tarefa) => {
  return { ...tarefa, concluida: !tarefa.concluida };
});
```

**Correção:**
```js
const novasTarefas = tarefas.map((tarefa) => {
  if (tarefa.id === id) {
    return { ...tarefa, concluida: !tarefa.concluida };
  }
  return tarefa;
});
```

---

## Bug #4 — O Contador Atrasado (State assíncrono)

**Arquivo:** `pages/index.js` — dentro de `handleToggleConcluida`

**Sintoma:** O contador de concluídas está sempre 1 passo atrás.

**Código Quebrado:**
```js
setTarefas(novasTarefas);
const totalConcluidas = tarefas.filter((t) => t.concluida).length; // usa o estado antigo!
setConcluidasContador(totalConcluidas);
```

**Correção:** Calcular com base no array NOVO, ou melhor ainda, derivar do estado:
```js
// Opção 1: usar novasTarefas em vez de tarefas
const totalConcluidas = novasTarefas.filter((t) => t.concluida).length;
setConcluidasContador(totalConcluidas);

// Opção 2 (melhor): remover concluidasContador e calcular direto no JSX
// const concluidasContador = tarefas.filter(t => t.concluida).length;
```

---

## Bug #5 — O Filtro Congelado (Dependência vazia no useMemo)

**Arquivo:** `pages/index.js` — `useMemo` de `tarefasFiltradas`

**Sintoma:** A aba "Concluídas" nunca atualiza. Precisa recarregar a página.

**Código Quebrado:**
```js
const tarefasFiltradas = useMemo(() => {
  // ...
}, []); // dependências vazias!
```

**Correção:**
```js
const tarefasFiltradas = useMemo(() => {
  // ...
}, [tarefas, abaAtiva]);
```

---

## Bug #6 — O Cronômetro Acelerado (Falta de cleanup no useEffect)

**Arquivo:** `components/Timer.js`

**Sintoma:** Clicar Iniciar → Pausar → Iniciar faz o timer pular de 2 em 2, depois 3 em 3, etc.

**Código Quebrado:**
```js
useEffect(() => {
  if (rodando) {
    setInterval(() => {
      setSegundos((s) => s + 1);
    }, 1000);
  }
}, [rodando]);
```

**Correção:**
```js
useEffect(() => {
  if (rodando) {
    const id = setInterval(() => {
      setSegundos((s) => s + 1);
    }, 1000);
    return () => clearInterval(id); // cleanup!
  }
}, [rodando]);
```

---

## Bug #7 — O Refresh Acidental (Falta do preventDefault)

**Arquivo:** `pages/index.js` — função `handleAdicionarTarefa`

**Sintoma:** Ao usar Enter no formulário, a página recarrega e perde tudo.

**Código Quebrado:**
```js
function handleAdicionarTarefa(e) {
  // falta e.preventDefault()
  if (!novoTitulo.trim()) return;
  // ...
}
```

**Correção:**
```js
function handleAdicionarTarefa(e) {
  e.preventDefault();
  if (!novoTitulo.trim()) return;
  // ...
}
```

---

## Bug #8 — O Zero Fantasma (Renderização condicional com &&)

**Arquivo:** `pages/index.js` — no JSX

**Sintoma:** Quando a lista está vazia, um gigante "0" aparece na tela.

**Código Quebrado:**
```jsx
{tarefasVisiveis.length && (
  <div className="task-list">...</div>
)}
```

**Correção:**
```jsx
{tarefasVisiveis.length > 0 && (
  <div className="task-list">...</div>
)}
```
Ou usar operador ternário:
```jsx
{tarefasVisiveis.length > 0 ? (
  <div className="task-list">...</div>
) : (
  <p>Nenhuma tarefa encontrada. Tudo feito! 🎉</p>
)}
```

---

## Bug #9 — A Busca Rigorosa (Case Sensitivity)

**Arquivo:** `pages/index.js` — filtro de busca

**Sintoma:** Pesquisar "estudar" não encontra "Estudar React".

**Código Quebrado:**
```js
tarefasFiltradas.filter((t) => t.titulo.includes(busca))
```

**Correção:**
```js
tarefasFiltradas.filter((t) =>
  t.titulo.toLowerCase().includes(busca.toLowerCase())
)
```

---

## Bug #10 — A Ordenação Caótica (Sort sem comparador)

**Arquivo:** `pages/index.js` — função `handleOrdenarPorPrioridade`

**Sintoma:** Prioridades ficam na ordem 1, 10, 2, 3... em vez de 1, 2, 3... 10.

**Código Quebrado:**
```js
const ordenadas = [...tarefas].sort();
```

**Correção:**
```js
const ordenadas = [...tarefas].sort((a, b) => a.prioridade - b.prioridade);
```

---

## Dicas para a Dinâmica

1. **Entregue o projeto rodando** — os alunos devem usar o app e perceber os comportamentos estranhos.
2. **Peça para documentar** — cada aluno anota o sintoma, localiza o bug no código e propõe a correção.
3. **Revisar em grupo** — discutam por que cada bug acontece (conceitos de imutabilidade, referência, ciclo de vida, etc.).
4. **Bônus:** Peça para adicionar testes unitários que validem as correções.
