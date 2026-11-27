<link rel="stylesheet" href="./tutorial.css">

# Tutorial Completo de Programação para Dispositivos Móveis e Tecnologias Web

Caros alunos do 8º período de Engenharia de Computação,

Elaborei este tutorial consolidando todos os conceitos fundamentais, fluxos arquiteturais e implementações práticas trabalhados em nossas aulas (materiais `MOBILE_005` a `MOBILE_009`). O objetivo deste material é servir como uma referência técnica sólida e detalhada para o domínio da nossa disciplina, cobrindo desde a arquitetura de renderização web e ciclo de deploy até o desenvolvimento multiplataforma, persistência local e reatividade em tempo real com bancos relacionais na nuvem.

Estudem com atenção cada bloco conceitual e as respectivas implementações. Compreender o porquê de cada linha de código é o caminho direto para o raciocínio correto na resolução de qualquer desafio técnico ou avaliação teórica e prática.

---

## 1. Fundamentos de Next.js e Arquiteturas Web Modernas

O Next.js é uma estrutura (framework) de código aberto para JavaScript, baseada em React e mantida pela Vercel. Ele estende os recursos convencionais do React ao introduzir renderização híbrida no lado do servidor e convenções estruturais que eliminam configurações repetitivas.

### 1.1 Modelos de Renderização: SSR, SSG e CSR

* **SSR (*Server-Side Rendering*):** A renderização ocorre dinamicamente no servidor a cada requisição do cliente. O servidor gera o código HTML pronto com os dados atualizados e envia a página pré-renderizada para o navegador. Isso otimiza drasticamente os índices de **SEO** (otimização para motores de busca) e garante tempos de visualização inicial rápidos.
* **SSG (*Static Site Generation*):** As páginas HTML são compiladas e geradas uma única vez durante a etapa de *build*. Indicado para conteúdos que não mudam frequentemente, garantindo máxima performance, tempo de resposta praticamente instantâneo e possibilidade de cache em redes de distribuição de conteúdo (CDN).
* **CSR (*Client-Side Rendering*):** Abordagem tradicional de SPAs (*Single Page Applications*), onde o servidor envia um pacote JavaScript mínimo e o próprio navegador do cliente renderiza os componentes via DOM após a carga.

### 1.2 Roteamento por Sistema de Arquivos (*File-System Routing*)

Diferente de abordagens tradicionais que exigem arquivos manuais de configuração de rotas (como XML ou roteadores declarativos complexos), o Next.js adota convenção sobre configuração:

* Qualquer arquivo JavaScript/JSX criado dentro do diretório `pages/` (por exemplo, `pages/index.jsx` ou `pages/sobre.jsx`) converte-se automaticamente em uma rota acessível da aplicação.
* Para definir qual componente representa a página renderizada, o Next.js exige a exportação por padrão (`export default function NomeDaPagina()`).

### 1.3 Recursos Integrados

* **Suporte Nativo a TypeScript:** Tipagem estática sem necessidade de configurações adicionais de *transpiler*.
* **API Routes:** Possibilidade de criar funções de backend e *endpoints* RESTful diretamente na pasta `pages/api/` dentro do próprio projeto.
* **Hot Code Reloading / Fast Refresh:** Recarregamento e atualização instantânea dos componentes alterados durante o desenvolvimento, preservando o estado local em tela.



---

## 2. Ciclo de Vida do Deploy de Software e Plataforma Vercel

O conceito de **Deploy** representa a série de etapas coordenadas para mover o código de software de um ambiente de desenvolvimento ou teste para o ambiente de **produção**, tornando a aplicação acessível e operacional para os usuários finais.

```
+---------------------------------------------------------------------------------------+
|                               CICLO DO DEPLOY DE SOFTWARE                            |
+---------------+----------------+---------------+---------------+--------------------+ |
| 1. Compilação | 2. Empacotam.  | 3. Transporte | 4. Instalação | 5. Configuração    | |
| Código-fonte  | Agrupamento de | Envio para o  | Extração no   | Variáveis de amb., | |
| gera binários | artefatos em   | servidor de   | ambiente de   | conexões de banco  | |
| ou bundles    | pacotes        | produção      | produção      | e chaves de API    | |
+---------------+----------------+---------------+---------------+--------------------+ |
|                                6. Ativação: Execução e Disponibilização               |
+---------------------------------------------------------------------------------------+

```

### Roteiro Prático: Do Git à Vercel

1. **Inicialização do Projeto:**
```bash
npm init -y
npm install react react-dom next

```


2. **Configuração de Scripts (`package.json`):**
```json
{
  "type": "module",
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start"
  }
}

```


3. **Controle de Versão e Envio Remoto:**
```bash
git add -A
git commit -m "Deploy inicial da aplicacao"
git push origin main

```


4. **Hospedagem na Vercel:** Conecta-se a conta do GitHub à plataforma Vercel, importa-se o repositório clonado e aciona-se o *Deploy*, gerando automaticamente o domínio público da aplicação web.



---

## 3. Comunicação entre Componentes com Props e Renderização de Listas

### 3.1 O Papel das Props

Em ecossistemas React/Next.js, as propriedades (**Props**) realizam a passagem de dados unidirecional do componente **Pai** para o componente **Filho**:

* São **somente leitura** (*read-only*): o componente filho jamais deve alterar as props que recebe.
* Podem trafegar tipos primitivos (strings, números, booleanos), coleções (arrays, objetos) e callbacks (funções manipuladoras de eventos).



```jsx
// Componente Filho: components/SignoCard.jsx
export default function SignoCard({ signo, imagem, dataInicio, dataFim }) {
  return (
    <div className="signo-card">
      <h2>{signo}</h2>
      <img src={imagem} alt={signo} />
      <p>{dataInicio} - {dataFim}</p>
    </div>
  );
}

```

### 3.2 Iteração com `.map()` e a Propriedade `key`

Para renderizar listas dinâmicas a partir de um array em aplicações web, utiliza-se o método `.map()`. É **obrigatório** fornecer uma propriedade `key` exclusiva no elemento raiz retornado pela iteração, permitindo ao algoritmo de reconciliação do React rastrear elementos que sofreram mutação, adição ou remoção:

```jsx
// Componente Pai: pages/index.jsx
import SignoCard from '../components/SignoCard';

const signosData = [
  { id: 1, signo: "Áries", imagem: "/aries.png", dataInicio: "21/03", dataFim: "19/04" },
  { id: 2, signo: "Touro", imagem: "/touro.png", dataInicio: "20/04", dataFim: "20/05" }
];

export default function Home() {
  return (
    <div className="signos-container">
      {signosData.map((item) => (
        <SignoCard
          key={item.id}
          signo={item.signo}
          imagem={item.imagem}
          dataInicio={item.dataInicio}
          dataFim={item.dataFim}
        />
      ))}
    </div>
  );
}

```

---

## 4. Arquiteturas de Desenvolvimento Mobile: Nativo, Híbrido e Cross-Platform

A escolha da arquitetura determina a performance, o acesso ao hardware e a manutenção do projeto:

| Abordagem | Linguagens / Tecnologias | Mecanismo de Execução | Vantagens | Desvantagens |
| --- | --- | --- | --- | --- |
| **Nativo** | Swift / Objective-C (iOS), Kotlin / Java (Android) | Código compilado direto para binário nativo da CPU do aparelho. | Desempenho máximo, acesso total e imediato aos recursos de hardware. | Custo e tempo elevados; duas bases de código separadas. |
| **Híbrido** | HTML5, CSS3, JavaScript (Ionic antigo, Cordova) | Executado dentro de uma camada embutida de navegador (**WebView**). | Código web reaproveitado; ciclo de entrega ágil. | Desempenho reduzido; dependência crítica de plugins; UX não nativa. |
| **Cross-Platform** | JavaScript / TypeScript (**React Native**), Dart (Flutter) | Comunicação através de ponte (*Bridge*) ou motor gráfico compilado, desenhando **componentes de interface nativos reais**. | Base única de código; desempenho expressivamente superior ao híbrido; visual e comportamento nativos. | Curva de adaptação para certas integrações e ponte nativa. |

### O Ecossistema Expo

O Expo opera como um conjunto abrangente de ferramentas e serviços construído sobre o React Native:

* **Expo Go:** Sandbox executável em celulares físicos que permite rodar e depurar a aplicação lendo o pacote via QR Code, dispensando a configuração prévia do Android Studio ou Xcode.


* **Expo CLI:** Linha de comando para inicializar (`npx create-expo-app`) e gerenciar o ciclo de vida do projeto.


* **Expo SDK:** Biblioteca padronizada de módulos que expõe APIs nativas (sensores, câmera, armazenamento, push notifications) de forma uniforme.


* **Workflows:**
* *Managed Workflow:* O desenvolvedor escreve exclusivamente JavaScript/TypeScript; a compilação nativa fica a cargo do Expo.


* *Bare Workflow:* Acesso direto aos diretórios nativos `android/` e `ios/` para manipulação de código nativo próprio.




* **Instalação com `npx expo install`:** Garante o alinhamento de versões de dependências homologadas e estáveis para a versão específica do SDK em uso.



---

## 5. Interface Gráfica Mobile: Componentes, Flexbox e Listas Otimizadas

### 5.1 De-Para entre HTML e React Native

No desenvolvimento móvel com React Native, elementos de marcação web comuns **não existem**. Todo elemento textual e estrutural deve empregar tags nativas da biblioteca `react-native`:

* `<div>` $\rightarrow$ `<View>`: Container de agrupamento de layout sem suporte a rolagem automática.


* `<span>`, `<p>`, `<h1>` $\rightarrow$ `<Text>`: Obrigatório para renderização de qualquer caractere textual. Textos soltos no JSX provocam erro de execução.


* `<button>`, `<a>` $\rightarrow$ `<TouchableOpacity>`, `<Pressable>`, `<Button>`: Componentes interativos de toque configurados via evento `onPress`.


* `<img>` $\rightarrow$ `<Image source="{...}">`: Componente visual que exige a propriedade `source` em vez de `src`.



### 5.2 Estilização e Particularidade Fundamental do Flexbox Mobile

Não se utilizam arquivos `.css` externos no React Native. Os estilos são instanciados por meio de objetos JavaScript utilizando a API `StyleSheet.create()`.

> **Diferença Crucial no Flexbox:**
> * Na Web tradicional, a propriedade `flexDirection` adota o padrão **`row`** (distribuição em linha horizontal).
> 
> 
> * No React Native, o valor padrão de `flexDirection` é **`column`** (distribuição em coluna vertical), refletindo a orientação física e o fluxo natural de rolagem dos dispositivos móveis.
> 
> 
> 
> 

### 5.3 Entradas de Texto e Controle de Estado

Diferente de certos formulários web, o texto inserido em um `<TextInput>` não vai para variáveis globais automaticamente. É indispensável vincular o valor a um estado local (`useState`), capturando as digitações pela propriedade `onChangeText`:

```jsx
const [tarefa, setTarefa] = useState('');

<TextInput
  style={styles.input}
  placeholder="Digite a tarefa..."
  value={tarefa}
  onChangeText={(valor) => setTarefa(valor)}
/>

```

### 5.4 `<FlatList>` vs. `.map()`: Otimização de Memória e Desempenho

O uso de `.map()` renderiza todos os itens do array de uma vez na árvore de visualização. Para listas extensas, isso consome recursos de forma excessiva e pode travar o aparelho móvel.

O componente **`<FlatList>`** resolve esse gargalo através de virtualização e **lazy loading** (renderização sob demanda), montando na memória e na tela apenas os elementos que estão atualmente na área visível ou próximos dela.

```jsx
<FlatList
  data={lista}
  keyExtractor={(item) => item.id.toString()}
  renderItem={({ item }) => (
    <View style={styles.itemCard}>
      <Text>{item.texto}</Text>
    </View>
  )}
  ListEmptyComponent={<Text>Nenhum item cadastrado.</Text>}
/>

```

* `data`: Fonte de dados em formato de array.


* `keyExtractor`: Função que retorna a chave identificadora única de cada item.


* `renderItem`: Função que instrui a renderização do layout para cada linha.


* `ListEmptyComponent`: Componente exibido quando a coleção de dados estiver vazia.



---

## 6. Navegação em Pilha (*Stack Navigator*) e Passagem de Parâmetros

A navegação mobile organiza-se frequentemente sobre uma estrutura de dados do tipo **Pilha** (*Stack* — *Last In, First Out*).

```
      ESTRUTURA DE PILHA (STACK NAVIGATOR)

       [ DetailsScreen ]  <-- Topo Visível (navigation.navigate)
             |
             v  navigation.goBack() desempilha
       [  HomeScreen   ]  <-- Base da Pilha

```

### 6.1 Configuração do Roteador Central (`App.js`)

```jsx
import React from 'react';
import { NavigationContainer } from '@react-navigation/native';
import { createNativeStackNavigator } from '@react-navigation/native-stack';
import HomeScreen from './src/screens/HomeScreen';
import DetailsScreen from './src/screens/DetailsScreen';

const Stack = createNativeStackNavigator();

export default function App() {
  return (
    <NavigationContainer>
      <Stack.Navigator initialRouteName="Home">
        <Stack.Screen name="Home" component={HomeScreen} options={{ title: 'Catálogo' }} />
        <Stack.Screen name="Details" component={DetailsScreen} options={{ title: 'Detalhes' }} />
      </Stack.Navigator>
    </NavigationContainer>
  );
}

```

### 6.2 Envio e Resgate de Dados Entre Telas

No ecossistema Android nativo com Java/Kotlin, a transmissão de objetos entre telas exigiria instâncias de `Intent`, `Bundle` e interfaces de serialização como `Parcelable`. No React Navigation, passa-se diretamente um objeto JavaScript no método de navegação:

1. **Na Tela de Origem (`HomeScreen.js`):**
```jsx
// Passagem do objeto no segundo argumento de navigate:
<TouchableOpacity 
  onPress={() => navigation.navigate('Details', { filme: item })}
>
  <Text>{item.titulo}</Text>
</TouchableOpacity>

```


2. **Na Tela de Destino (`DetailsScreen.js`):**
O objeto injetado é lido por desestruturação a partir de `route.params`:


```jsx
export default function DetailsScreen({ route, navigation }) {
  const { filme } = route.params;

  return (
    <View>
      <Text>{filme.titulo}</Text>
      <Text>{filme.sinopse}</Text>
      <Button title="Voltar" onPress={() => navigation.goBack()} />
    </View>
  );
}

```


3. **Efeito de `navigation.goBack()`:** Remove a tela atual do topo da pilha, desmonta o componente e devolve a visualização para a tela imediatamente anterior do histórico.



---

## 7. Persistência de Dados Local com `AsyncStorage`

A biblioteca `@react-native-async-storage/async-storage` oferece armazenamento persistente local no modelo **Chave-Valor**, comportando-se no dispositivo de forma análoga ao `localStorage` dos navegadores web.

### 7.1 A Regra de Tipagem e a Conversão de Objetos

* **Limitação Técnica:** O `AsyncStorage` lê e armazena **exclusivamente valores do tipo `string**`.


* **Leitura (`JSON.parse`):** O método `getItem` recupera o valor em formato texto. Para realizar operações de manipulação (como `.find()`, `.filter()` ou `.push()`), devemos desserializar a string de volta para array/objeto JavaScript usando `JSON.parse()`.


* **Escrita (`JSON.stringify`):** Como o armazenamento não aceita objetos diretamente, é obrigatório serializar o array ou objeto JavaScript em texto JSON usando `JSON.stringify()` antes de invocar `setItem`.


* **Natureza Assíncrona:** Todas as operações retornam *Promises*. O uso de `async/await` com blocos `try/catch` é indispensável para evitar o travamento da thread de renderização da interface e tratar eventuais falhas de I/O em disco.



### 7.2 Implementação do Padrão de Leitura e Gravação (`DetailsScreen.js`)

```jsx
import AsyncStorage from '@react-native-async-storage/async-storage';
import { Alert } from 'react-native';

const salvarFavorito = async () => {
  try {
    // 1. Resgate dos dados brutos (retorna string ou null)
    const favoritosAtuais = await AsyncStorage.getItem('@cinefatec_favoritos');
    
    // 2. Desserialização e tratamento de lista vazia inicial
    let listaSalva = favoritosAtuais ? JSON.parse(favoritosAtuais) : [];

    // 3. Verificação de integridade / duplicidade
    const jaExiste = listaSalva.find(f => f.id === filme.id);
    if (jaExiste) {
      Alert.alert("Aviso", "Este filme já está nos favoritos!");
      return;
    }

    // 4. Mutação da coleção em memória
    listaSalva.push(filme);

    // 5. Serialização obrigatória e gravação persistente em disco
    await AsyncStorage.setItem('@cinefatec_favoritos', JSON.stringify(listaSalva));
    
    Alert.alert("Sucesso", "Filme salvo com sucesso!");
    navigation.goBack();
  } catch (error) {
    Alert.alert("Erro", "Falha na gravação dos dados locais.");
  }
};

```

---

## 8. Backend-as-a-Service (BaaS) com Supabase e Políticas de RLS

O **Supabase** é uma infraestrutura aberta de serviços de backend projetada como alternativa ao Google Firebase. O diferencial técnico central reside no fato de utilizar o **PostgreSQL** — um banco de dados relacional clássico e escalável — em vez de bancos NoSQL proprietários.

### 8.1 Row Level Security (RLS)

O RLS é a camada de segurança que restringe quem pode consultar, inserir, alterar ou deletar registros em uma tabela do PostgreSQL:

* **Comportamento Padrão:** Assim que o RLS é ativado na tabela, ela fica totalmente bloqueada para o público. Consultas da aplicação retornarão coleções vazias ou erro.


* **Políticas (*Policies*):** É necessário criar regras explícitas especificando operações autorizadas (`SELECT`, `INSERT`, `UPDATE`, `DELETE` ou `ALL`) para determinados perfis ou permissões públicas.



### 8.2 Inicialização do Cliente (`src/services/supabase.js`)

```javascript
import 'react-native-url-polyfill/auto';
import { createClient } from '@supabase/supabase-js';

const supabaseUrl = 'https://seu-projeto.supabase.co';
const supabaseKey = 'sua-chave-anon-publica';

export const supabase = createClient(supabaseUrl, supabaseKey);

```

### 8.3 Operações de CRUD com a Biblioteca `@supabase/supabase-js`

* **Create (Inserção):**
```javascript
const { error } = await supabase
  .from('books')
  .insert([{ title: 'Dom Casmurro', author: 'Machado de Assis' }]);

```


* **Read (Consulta com Ordenação):**
```javascript
const { data, error } = await supabase
  .from('books')
  .select('*')
  .order('id', { ascending: false });

```


* **Update (Atualização Filtrada):**
```javascript
const { error } = await supabase
  .from('books')
  .update({ title: 'Novo Título', author: 'Novo Autor' })
  .eq('id', livroId); // O filtro .eq() garante atualização pontual

```


* **Delete (Exclusão por ID):**
```javascript
const { error } = await supabase
  .from('books')
  .delete()
  .eq('id', livroId);

```



### 8.4 Reutilização de Telas e o Hook `useFocusEffect`

* **Formulário Híbrido:** Uma única tela (`BookFormScreen`) atende tanto a criação quanto a edição. Se receber um objeto via rota (`route.params?.book`), ela preenche os campos e executa `.update().eq('id', ...)`. Caso o parâmetro não exista, atua em modo de inserção via `.insert()`.


* **Atualização Reativa de Foco (`useFocusEffect`):** O hook convencional `useEffect` com array de dependências vazio executa apenas na montagem inicial da tela. Ao navegar para um formulário e retornar via `navigation.goBack()`, a tela de listagem não sofre nova montagem, mantendo dados defasados. O **`useFocusEffect`** (em conjunto com `useCallback`) escuta o evento de foco na tela, disparando o recarregamento dos dados toda vez que o usuário retorna à listagem.



```jsx
import { useFocusEffect } from '@react-navigation/native';
import React, { useState, useCallback } from 'react';

useFocusEffect(
  useCallback(() => {
    fetchBooks(); // Reexecuta a consulta no banco sempre que a tela ganha foco
  }, [])
);

```
