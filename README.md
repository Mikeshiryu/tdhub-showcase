<a href="https://mikeshiryu.github.io/tdhub-showcase/demo/"><img src="./assets/readme/capa.png" width="100%" alt="T&amp;D Hub. O painel que eu queria ter no treinamento"></a>

# T&D Hub

Eu cuido dos treinamentos do chatPro e fiz este sistema para mim primeiro. O gestor faz o pedido por ali, eu acompanho prazo e turma, e no fim do trimestre o relatório já está montado.

**[Abrir a demonstração](https://mikeshiryu.github.io/tdhub-showcase/demo/)** | [Ler sobre ele no site](https://mikeshiryu.github.io/projetos/td-hub/)

Fiz este sistema no chatPro, onde eu trabalho. O código é da empresa e fica fechado, então aqui você encontra a demonstração, com dados inventados.

<a href="https://mikeshiryu.github.io/tdhub-showcase/demo/"><img src="./assets/readme/demo.gif" width="100%" alt="Demonstração em movimento: T&amp;D Hub, com dados fictícios"></a>

## O caminho de um treinamento

<p>
  <picture>
    <source media="(max-width: 640px)" srcset="./assets/readme/fluxo-td-hub-celular.svg">
    <img src="./assets/readme/fluxo-td-hub.svg" width="100%" alt="Caminho do dado em T&amp;D Hub. 1, Pedido: o gestor abre a demanda com prazo. 2, Turma: aula, presença e prova. 3, Pesquisa: link aberto, resposta sem login. 4, Regra dos 3: o banco segura até a terceira resposta. 5, Relatório: prazo, horas de aula e NPS.">
  </picture>
</p>

## Por que eu fiz assim

O que mais me preocupava era a pesquisa anônima. Eu podia só esconder o nome na tela, mas o dado continuaria no banco. Preferi separar em duas tabelas, uma com quem respondeu e outra com as respostas, sem nenhuma coluna que ligue as duas. O mínimo de três respostas também é conferido no banco, então vale para qualquer tela que eu fizer depois.

A data da turma eu guardo como dia de calendário, sem hora. Com hora e fuso no meio, a turma do dia 10 pode acabar aparecendo no dia 9, e aí o relatório vai junto.

Para a prova impressa dava para usar uma biblioteca de PDF, mas seria mais uma coisa para manter, e o navegador já imprime bem. Fiz em CSS e deixei um teste cuidando da margem.

Os dados têm duas versões, uma de exemplo e outra de produção. Assim eu consigo abrir o sistema e testar como administrador, treinador ou gestor sem precisar de conta.

## Um pedaço do código

É esta função que segura o resultado da pesquisa. Com duas respostas ela volta vazia, e a partir da terceira mostra a média.

```sql
create function resultado(pesquisa uuid)
returns table (nota numeric, respostas bigint)
language sql stable security definer set search_path = public
as $$
  select avg(r.nota), count(*)
  from respostas r
  where r.pesquisa_id = pesquisa
  having count(*) >= 3;
$$;
```

Escrevi este exemplo só para o README, já que o código do sistema é fechado.

## O que eu usei

| Peça | Onde entra |
|---|---|
| React, TypeScript e Tailwind | Telas de administrador, treinador e gestor |
| Supabase e PostgreSQL | Login, dados e permissão por linha |
| CSS de impressão | Prova e gabarito comentado |
| Testes automáticos | Mais de 2.200, para proteger o que já funciona |

<details>
<summary><b>Ver as telas</b></summary>
<br>

| <img src="./assets/readme/tela-relatorios.png" width="100%" alt="O relatório do trimestre, do jeito que a gestão recebe"> | <img src="./assets/readme/tela-turmas.png" width="100%" alt="Como cada turma está indo"> |
|---|---|
| O relatório do trimestre, do jeito que a gestão recebe | Como cada turma está indo |

| <img src="./assets/readme/tela-inicio.png" width="100%" alt="A primeira tela do dia, com o que vence antes no topo"> | <img src="./assets/readme/tela-demandas.png" width="100%" alt="Os pedidos, com o prazo e as horas de cada um"> |
|---|---|
| A primeira tela do dia, com o que vence antes no topo | Os pedidos, com o prazo e as horas de cada um |

<img src="./assets/readme/tela-resultado.png" width="100%" alt="O que a turma achou e o quanto ela guardou depois">

O que a turma achou e o quanto ela guardou depois

</details>

---

Michael Wanderson | [Perfil](https://github.com/Mikeshiryu) | [Site](https://mikeshiryu.github.io/) | [LinkedIn](https://www.linkedin.com/in/michael-wanderson-5aba862b7/)
