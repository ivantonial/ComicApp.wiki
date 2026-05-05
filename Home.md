# ComicVineApp · Guia de Desenvolvimento

Bem-vindo à Wiki do **ComicVineApp** — um aplicativo iOS em SwiftUI que consome a [ComicVine API](https://comicvine.gamespot.com/api/) para exibir informações sobre personagens de quadrinhos.

Esta Wiki documenta os **padrões de código, arquitetura e boas práticas** adotadas no projeto. Toda nova contribuição deve seguir as diretrizes descritas nas páginas abaixo.

---

## 📚 Índice

### 🏛️ [Arquitetura](Arquitetura)
Padrão **MVVM-C** adotado no projeto e o uso de **Use Cases** para encapsular regras de negócio e chamadas de rede.

### ✍️ [Padrões de Código](Padroes-de-Codigo)
Convenções obrigatórias de código: inicialização de Views, `async/await`, gerenciamento de estado, componentes reutilizáveis, enums decodificáveis, fixtures de teste, threading e layout.

---

## 🚀 Stack do Projeto

- **Linguagem:** Swift 6 (com strict concurrency)
- **UI:** SwiftUI
- **Arquitetura:** MVVM-C (Model-View-ViewModel-Coordinator)
- **Networking:** Alamofire
- **Persistência:** Core Data
- **Testes:** Swift Testing + XCTest
- **Modularização:** Swift Packages independentes

---

## 🤝 Como contribuir

1. Leia as páginas de [Arquitetura](Arquitetura) e [Padrões de Código](Padroes-de-Codigo) antes de abrir um Pull Request.
2. Garanta cobertura de testes para novas funcionalidades.
3. Siga as convenções de nomenclatura e organização de módulos descritas nesta Wiki.
