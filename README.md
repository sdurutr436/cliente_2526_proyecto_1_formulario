# Práctica DOM Angular – Apuntes Standalone y Manejo de Eventos

## 1. Explicación del archivo AppComponent

Este componente sigue la arquitectura moderna de Angular (standalone) y muestra manipulación del DOM y eventos.

### Código base

```typescript
import { Component, ViewChild, ElementRef, AfterViewInit } from '@angular/core';
import { CommonModule } from '@angular/common';

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [CommonModule],
  templateUrl: './app.html',
  styleUrls: ['./app.css']
})

export class AppComponent implements AfterViewInit {
  title = 'Práctica DOM Angular';
  items: string[] = ['Elemento 1', 'Elemento 2'];
  inputText = '';
  @ViewChild('content') contentRef!: ElementRef<HTMLDivElement>;
  ngAfterViewInit() {
    // Modificamos el contenido y estilo dinámicamente
    if (this.contentRef) {
      this.contentRef.nativeElement.style.backgroundColor = this.detectBrowser() === 'Chrome' ?
        'lightblue' : 'lightgreen';
      this.contentRef.nativeElement.textContent += ' (Modificado dinámicamente)';
    }
  }

  addItem() {
    this.items.push(`Elemento ${this.items.length + 1}: ${this.inputText}`);
  }
  onInputChange(event: Event) {
    const target = event.target as HTMLInputElement;
    this.inputText = target.value;
  }
  detectBrowser(): string {
    const userAgent = navigator.userAgent;
    if (userAgent.includes('Chrome') && !userAgent.includes('Edg')) {
      return 'Chrome';
    } else if (userAgent.includes('Firefox')) {
      return 'Firefox';
    } else if (userAgent.includes('Edg')) {
      return 'Edge';
    }
    return 'Otro';
  }
}
```


### Explicación por bloques

**Standalone Component**

- standalone: true → El componente funciona sin declararse en un NgModule tradicional.
- imports: [CommonModule] → Permite usar directivas básicas de Angular como *ngFor y *ngIf.

**Acceso y modificación del DOM**

- @ViewChild('content') contentRef → Permite obtener una referencia directa al elemento HTML etiquetado así en el template (\#content).
- Se accede y manipula el DOM tras el render usando ngAfterViewInit.

**Manejo de eventos**

- onInputChange(event: Event) → Captura el valor de un <input> con cada pulsación y lo actualiza en la propiedad inputText.
- addItem() → Añade el valor actual del input como nuevo elemento de la lista (items).

**Detección de navegador**

- detectBrowser() → Devuelve el nombre del navegador del usuario según el userAgent, para modificar la UI dependiendo del navegador.

***

## 2. Dudas resueltas y ampliación

### ViewChild – Tipos y variantes

- @ViewChild('ref') ref!: ElementRef<Tipo>;
    - El tipo se ajusta al elemento:

```
- <div #content>: ElementRef<HTMLDivElement>
```

```
- <button #btn>: ElementRef<HTMLButtonElement>
```

```
- <input #input>: ElementRef<HTMLInputElement>
```

- Puedes usar ElementRef<any> o solo ElementRef si quieres flexibilidad, pero pierdes tipado.

**Decoradores relacionados:**

- @ViewChildren: Para obtener una colección de elementos.
- @ContentChild y @ContentChildren: Referencia a elementos pasados por <ng-content>.

***

### Ciclos de vida de Angular

- ngOnInit: Al crear el componente.
- ngAfterViewInit: Cuando la vista y las referencias están listas (ideal para usar ViewChild).
- ngAfterViewChecked, ngDoCheck: Hooks para revisar/cambiar la vista.
- ngOnDestroy: Al destruir el componente (por ejemplo, limpiar recursos).

***

### Manejo de eventos y formularios

**Múltiples inputs (formulario):**

```html
<input name="nombre" (input)="onInputChange($event)">
<input name="apellido" (input)="onInputChange($event)">
```

```typescript
onInputChange(event: Event) {
  const target = event.target as HTMLInputElement;
  if (target.name === 'nombre') {
    this.nombre = target.value;
  } else if (target.name === 'apellido') {
    this.apellido = target.value;
  }
}
```

Para formularios más complejos, se recomienda usar [ngModel] o formularios reactivos.

**Otros eventos comunes en Angular:**

```
- (click): clicks en cualquier elemento (<button>, <div>, etc.)
```

- (change): cambio en input, select, checkbox...
- (keyup), (keydown): pulsaciones de tecla.
- (focus), (blur): entrada/salida de foco.
- (submit): envío de formulario (<form>).

***

### Standalone Component y sus imports

- Un componente standalone es autónomo y no necesita estar enlazado a un NgModule general.
- imports:[CommonModule] permite usar directivas básicas en el template.
- Lo que uses en el template, debes importarlo explícitamente por componente (ejemplo: FormsModule).

**Comparación rápida:**

- Tradicional (NgModule):
    - Declarar componentes en un módulo
    - Más complejo en proyectos pequeños
- Standalone:
    - Cada componente gestiona sus dependencias en imports
    - Más modular y directo

***

## Mini resumen final

- Standalone: Sin NgModule, todo en el propio componente.
- @ViewChild: Acceso directo al DOM tras render.
- Eventos: Muchos listeners posibles según el control.
- Imports: Todo lo que uses en el template debe ir en imports.

***