# 📱 **React Native: Fundamentos e Uso Prático**

---

## **1. O que é o React Native**

O **React Native** é um **framework de código aberto** criado pela **Meta (antigo Facebook)** que permite desenvolver aplicativos móveis para **Android e iOS** utilizando **JavaScript** e a biblioteca **React**.
Seu diferencial está em **renderizar componentes nativos**, ou seja, os botões, textos e elementos visuais não são simples simulações — são os mesmos elementos que o sistema operacional usa em apps escritos em código nativo.

Isso garante **desempenho próximo ao nativo**, mas com **uma única base de código** e toda a produtividade do ecossistema JavaScript.

Com o React Native, um desenvolvedor web familiarizado com **HTML, CSS e JavaScript** consegue migrar facilmente para o mundo mobile, aproveitando o mesmo raciocínio de componentes reutilizáveis e manipulação de estado já utilizado no React para web.

---

## **2. Estrutura de um Projeto React Native**

Um projeto React Native típico contém diversos arquivos e pastas, mas os principais são:

* **`App.js`** – é o ponto de entrada do aplicativo. É onde o primeiro componente é declarado e exportado.
* **`package.json`** – contém as dependências e scripts do projeto.
* **`node_modules/`** – pasta onde ficam todas as bibliotecas instaladas via npm ou yarn.
* **`assets/`** – pasta usada para armazenar imagens, ícones e fontes.
* **`components/`** – onde geralmente ficam os componentes criados pelo desenvolvedor.

Um exemplo simples de estrutura:

```bash
meuApp/
├── App.js
├── package.json
├── assets/
│   ├── icon.png
│   └── splash.png
└── components/
    ├── Header.js
    └── Card.js
```

E o arquivo `App.js` pode começar assim:

```javascript
import React from 'react';
import { Text, View } from 'react-native';

export default function App() {
  return (
    <View>
      <Text>Olá, mundo!</Text>
    </View>
  );
}
```

O componente `View` funciona como uma “div” do HTML — ele é um contêiner para outros elementos. O `Text` é usado para exibir textos na tela.

---

## **3. Principais Componentes do React Native**

O React Native oferece uma série de **componentes básicos** que representam os elementos fundamentais de uma interface mobile.
A seguir estão os mais importantes:

### **a) View**

É o contêiner principal, semelhante à `<div>` do HTML.
Pode agrupar outros componentes, definir alinhamentos e aplicar estilos.

```javascript
<View style={{ flex: 1, justifyContent: 'center', alignItems: 'center' }}>
  <Text>Bem-vindo ao React Native!</Text>
</View>
```

### **b) Text**

Usado para exibir textos na tela.
Diferente do HTML, o React Native exige que todo texto esteja dentro de um componente `<Text>`.

```javascript
<Text style={{ fontSize: 20, color: 'blue' }}>Olá, React Native!</Text>
```

### **c) Image**

Permite exibir imagens locais ou remotas.

```javascript
<Image
  source={{ uri: 'https://reactnative.dev/img/tiny_logo.png' }}
  style={{ width: 50, height: 50 }}
/>
```

### **d) TextInput**

Campo de entrada de texto (equivalente ao `<input>` do HTML).

```javascript
<TextInput
  placeholder="Digite seu nome"
  style={{ borderWidth: 1, padding: 8, width: 200 }}
/>
```

### **e) Button**

Componente básico de botão. Pode ser estilizado de forma simples ou substituído por bibliotecas mais completas (como TouchableOpacity).

```javascript
<Button title="Enviar" onPress={() => alert('Enviado!')} />
```

### **f) ScrollView**

Permite rolagem vertical ou horizontal de conteúdo.

```javascript
<ScrollView>
  <Text>Item 1</Text>
  <Text>Item 2</Text>
  <Text>Item 3</Text>
</ScrollView>
```

### **g) FlatList**

Componente ideal para listas grandes e dinâmicas.

```javascript
<FlatList
  data={[{id: '1', nome: 'João'}, {id: '2', nome: 'Maria'}]}
  renderItem={({ item }) => <Text>{item.nome}</Text>}
  keyExtractor={item => item.id}
/>
```

---

## **4. Estilização no React Native**

No React Native, o estilo dos componentes é definido por meio de objetos JavaScript, utilizando propriedades muito semelhantes ao CSS, mas com **nomes em camelCase**.

Exemplo básico:

```javascript
import { StyleSheet } from 'react-native';

const estilos = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: '#f0f0f0',
    justifyContent: 'center',
    alignItems: 'center'
  },
  texto: {
    fontSize: 24,
    color: '#333'
  }
});
```

E o uso:

```javascript
<View style={estilos.container}>
  <Text style={estilos.texto}>Olá, React Native!</Text>
</View>
```

As propriedades mais comuns incluem:

* **backgroundColor**: cor de fundo
* **color**: cor do texto
* **padding / margin**: espaçamento interno e externo
* **flex, justifyContent, alignItems**: controle de layout com **Flexbox**
* **borderWidth / borderColor / borderRadius**: bordas e cantos arredondados

O React Native usa **Flexbox** como sistema de posicionamento padrão, o que facilita o alinhamento e dimensionamento dos elementos de forma responsiva.

---

## **5. O Expo e sua Importância**

O **Expo** é uma ferramenta que simplifica o uso do React Native, funcionando como uma camada que gerencia configurações nativas de forma automática.

Sem o Expo, seria necessário configurar manualmente o ambiente Android e iOS (com Android Studio, Xcode, SDKs, etc.), o que pode ser complexo.
Com o Expo, basta instalar o CLI e começar o projeto com um único comando:

```bash
npx create-expo-app meuApp
cd meuApp
npx expo start
```

O Expo oferece recursos valiosos, como:

* Visualização do app em tempo real no celular via QR Code (com o app “Expo Go”).
* Acesso facilitado a sensores, câmera, localização, notificações e armazenamento.
* Sistema de build simplificado para gerar o app final.

### **Principais Vantagens do Expo**

* Facilidade de configuração (sem precisar de Android Studio ou Xcode).
* Atualização automática do aplicativo durante o desenvolvimento.
* Grande número de bibliotecas prontas e integradas.

O Expo é ideal para **iniciantes e projetos educacionais**, mas também pode ser usado profissionalmente com o **EAS Build (Expo Application Services)**, que permite gerar APKs e publicá-los nas lojas.

---

## **6. Construção e Build do Aplicativo**

Quando o aplicativo está pronto, é hora de gerar os arquivos para distribuição.

Se estiver usando **Expo**, o processo é simples:

1. Instale o EAS CLI:

   ```bash
   npm install -g eas-cli
   ```

2. Faça login:

   ```bash
   eas login
   ```

3. Crie o build:

   ```bash
   eas build -p android
   ```

   ou

   ```bash
   eas build -p ios
   ```

Isso gera um arquivo `.apk` (para Android) ou `.ipa` (para iOS), pronto para ser enviado às lojas de aplicativos.

Se o projeto for **React Native puro (sem Expo)**, o processo envolve:

* Uso do Android Studio para gerar o APK.
* Uso do Xcode para gerar o arquivo IPA.
* Configuração de chaves de assinatura, permissões e ícones.

---

## **7. Bibliotecas e Ferramentas Comuns**

O ecossistema do React Native é vasto. Algumas bibliotecas populares incluem:

* **React Navigation:** Navegação entre telas.
* **Axios:** Requisições HTTP e integração com APIs.
* **AsyncStorage:** Armazenamento local de dados.
* **React Native Paper / Native Base:** Conjuntos de componentes prontos e estilizados.
* **Lottie:** Animações interativas.
* **Expo Camera / Expo Location:** Acesso a câmera e geolocalização.

---

## **8. Boas Práticas de Desenvolvimento**

1. **Organização de pastas:** separar componentes, estilos e telas.
2. **Componentização:** dividir a interface em partes reutilizáveis.
3. **Uso do TypeScript:** melhora a segurança e a previsibilidade do código.
4. **Gerenciamento de estado:** usar hooks como `useState` e `useEffect`.
5. **Responsividade:** testar o app em diferentes tamanhos de tela.
6. **Performance:** evitar re-renderizações desnecessárias, usar `FlatList` para listas longas.

---

## **9. Conclusão**

O React Native representa uma revolução no desenvolvimento mobile. Ele une o poder da **programação nativa** com a **simplicidade e agilidade do JavaScript**, tornando-se ideal para quem deseja criar aplicativos modernos de forma rápida e eficiente.

Com o apoio do **Expo**, o processo se torna ainda mais acessível, permitindo que estudantes e desenvolvedores iniciantes experimentem o mundo do desenvolvimento de aplicativos reais sem barreiras complexas.

Aprender React Native é um passo importante para quem deseja entrar no mercado de tecnologia móvel, pois é uma das ferramentas mais requisitadas atualmente — tanto em startups quanto em grandes empresas globais.
