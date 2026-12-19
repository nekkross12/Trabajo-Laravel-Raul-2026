# Proyecto Laravel: Gestión de Tienda de Informática (IAW) — Configuración con SQLite

Este archivo contiene todo el código fuente y los pasos completos para montar la aplicación en Laravel utilizando **SQLite** como motor de base de datos local, incluyendo la relación **1:N (Categorías → Artículos)** y las **5 opciones de menú** requeridas.

---

## 1. Creación del proyecto y configuración de SQLite

### Paso 1: Crear el proyecto y generar los archivos base
Ejecuta estos comandos en tu terminal:

```bash
composer create-project laravel/laravel tienda-informatica
cd tienda-informatica

# Crear modelo Categoria con su migración
php artisan make:model Categoria -m

# Crear modelo Articulo con su migración
php artisan make:model Articulo -m

# Crear el controlador principal
php artisan make:controller ArticuloController
```

### Paso 2: Crear el archivo vacío de SQLite
Dentro de la carpeta `tienda-informatica`, genera el fichero donde se guardarán las tablas y registros:

```bash
touch database/database.sqlite
```

### Paso 3: Configurar el archivo oculto `.env`
Abre el archivo `.env` en la raíz del proyecto (`nano .env`) y deja el bloque de base de datos exactamente así (con `DB_CONNECTION=sqlite` activo y el resto comentado con `#`):

```env
DB_CONNECTION=sqlite
# DB_HOST=127.0.0.1
# DB_PORT=3306
# DB_DATABASE=tienda_informatica
# DB_USERNAME=root
# DB_PASSWORD=
```

*(Si al listar los archivos con `ls -la` solo vieras `.env.example`, ejecuta `cp .env.example .env && php artisan key:generate` antes de editarlo).*

---

## 2. Migraciones (Estructura de Tablas y Relación 1:N)

> **Importante:** La migración de `categorias` debe tener una fecha/hora anterior a la de `articulos` para que la clave foránea `categoria_id` pueda referenciarla sin errores.

### `database/migrations/2026_01_01_000001_create_categorias_table.php`
```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    public function up(): void
    {
        Schema::create('categorias', function (Blueprint $table) {
            $table->id();
            $table->string('codigo', 10)->unique(); // Ej: PORT, COMP, PERI
            $table->string('nombre', 100);          // Ej: Portátiles, Componentes
            $table->timestamps();
        });
    }

    public function down(): void
    {
        Schema::dropIfExists('categorias');
    }
};
```

### `database/migrations/2026_01_01_000002_create_articulos_table.php`
```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    public function up(): void
    {
        Schema::create('articulos', function (Blueprint $table) {
            $table->id();
            $table->string('descripcion', 255);
            $table->decimal('precio', 8, 2);
            $table->integer('stock');
            // Clave foránea que establece la relación 1:N con categorias
            $table->foreignId('categoria_id')
                  ->constrained('categorias')
                  ->onDelete('cascade');
            $table->timestamps();
        });
    }

    public function down(): void
    {
        Schema::dropIfExists('articulos');
    }
};
```

---

## 3. Modelos Eloquent (`app/Models/`)

### `app/Models/Categoria.php`
```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\Model;

class Categoria extends Model
{
    use HasFactory;

    protected $table = 'categorias';

    protected $fillable = [
        'codigo',
        'nombre',
    ];

    // Relación 1:N -> Una categoría tiene muchos artículos
    public function articulos()
    {
        return $this->hasMany(Articulo::class, 'categoria_id');
    }
}
```

### `app/Models/Articulo.php`
```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\Model;

class Articulo extends Model
{
    use HasFactory;

    protected $table = 'articulos';

    protected $fillable = [
        'id',
        'descripcion',
        'precio',
        'stock',
        'categoria_id',
    ];

    // Relación inversa N:1 -> Un artículo pertenece a una única categoría
    public function categoria()
    {
        return $this->belongsTo(Categoria::class, 'categoria_id');
    }
}
```

---

## 4. Seeder de Datos Iniciales (`database/seeders/DatabaseSeeder.php`)

Este archivo carga categorías y artículos de prueba automáticamente al ejecutar `php artisan migrate --seed`:

```php
<?php

namespace Database\Seeders;

use Illuminate\Database\Seeder;
use App\Models\Categoria;
use App\Models\Articulo;

class DatabaseSeeder extends Seeder
{
    public function run(): void
    {
        $portatiles = Categoria::create(['codigo' => 'PORT', 'nombre' => 'Portátiles']);
        $componentes = Categoria::create(['codigo' => 'COMP', 'nombre' => 'Componentes PC']);
        $perifericos = Categoria::create(['codigo' => 'PERI', 'nombre' => 'Periféricos']);
        $monitores = Categoria::create(['codigo' => 'MONI', 'nombre' => 'Monitores']);
        $almacenamiento = Categoria::create(['codigo' => 'ALMA', 'nombre' => 'Almacenamiento']);

        Articulo::create([
            'descripcion' => 'Portátil Lenovo ThinkPad E16 i7 16GB RAM',
            'precio' => 949.99,
            'stock' => 8,
            'categoria_id' => $portatiles->id,
        ]);

        Articulo::create([
            'descripcion' => 'Tarjeta Gráfica NVIDIA RTX 4060 8GB GDDR6',
            'precio' => 329.50,
            'stock' => 4,
            'categoria_id' => $componentes->id,
        ]);

        Articulo::create([
            'descripcion' => 'Teclado Mecánico Logitech G Pro TKL',
            'precio' => 119.00,
            'stock' => 15,
            'categoria_id' => $perifericos->id,
        ]);

        Articulo::create([
            'descripcion' => 'Monitor Dell UltraSharp 27" 4K IPS',
            'precio' => 489.00,
            'stock' => 2,
            'categoria_id' => $monitores->id,
        ]);

        Articulo::create([
            'descripcion' => 'Disco SSD NVMe Samsung 990 Pro 1TB',
            'precio' => 95.00,
            'stock' => 0,
            'categoria_id' => $almacenamiento->id,
        ]);
    }
}
```

---

## 5. Rutas (`routes/web.php`)

```php
<?php

use Illuminate\Support\Facades\Route;
use App\Http\Controllers\ArticuloController;

// OPCIÓN 1: Inicio (Página de bienvenida)
Route::get('/', [ArticuloController::class, 'inicio'])->name('inicio');

// OPCIÓN 2: Entrada de datos (Formulario y guardado)
Route::get('/articulos/crear', [ArticuloController::class, 'create'])->name('articulos.create');
Route::post('/articulos', [ArticuloController::class, 'store'])->name('articulos.store');

// OPCIÓN 3: Listado general de artículos
Route::get('/articulos', [ArticuloController::class, 'index'])->name('articulos.index');

// OPCIÓN 4: Listado filtrado de artículos
Route::get('/articulos/filtrar', [ArticuloController::class, 'filtrar'])->name('articulos.filtrar');

// OPCIÓN 5 (MEJORA): Modificar y/o borrar artículos mediante SELECT
Route::get('/articulos/gestionar', [ArticuloController::class, 'gestionar'])->name('articulos.gestionar');
Route::put('/articulos/{id}', [ArticuloController::class, 'update'])->name('articulos.update');
Route::delete('/articulos/{id}', [ArticuloController::class, 'destroy'])->name('articulos.destroy');
```

---

## 6. Controlador (`app/Http/Controllers/ArticuloController.php`)

```php
<?php

namespace App\Http\Controllers;

use Illuminate\Http\Request;
use App\Models\Articulo;
use App\Models\Categoria;

class ArticuloController extends Controller
{
    // OPCIÓN 1: Página de bienvenida con resumen de inventario
    public function inicio()
    {
        $totalArticulos = Articulo::count();
        $totalCategorias = Categoria::count();
        $stockTotal = Articulo::sum('stock');

        return view('articulos.inicio', compact('totalArticulos', 'totalCategorias', 'stockTotal'));
    }

    // OPCIÓN 2 (Vista): Formulario de alta de producto
    public function create()
    {
        $categorias = Categoria::orderBy('nombre')->get();
        return view('articulos.create', compact('categorias'));
    }

    // OPCIÓN 2 (Proceso): Guardar producto en la base de datos
    public function store(Request $request)
    {
        $datosValidados = $request->validate([
            'id' => 'nullable|integer|min:1|unique:articulos,id',
            'descripcion' => 'required|string|max:255',
            'precio' => 'required|numeric|min:0',
            'stock' => 'required|integer|min:0',
            'categoria_id' => 'required|exists:categorias,id',
        ], [
            'id.unique' => 'El ID indicado ya está ocupado por otro artículo.',
            'descripcion.required' => 'La descripción del producto es obligatoria.',
            'precio.required' => 'Debes indicar un precio válido.',
            'stock.required' => 'Debes indicar el stock inicial.',
            'categoria_id.required' => 'Selecciona una categoría válida.',
        ]);

        // Si el campo ID se dejó vacío, lo eliminamos para que SQLite use autoincremento
        if (empty($datosValidados['id'])) {
            unset($datosValidados['id']);
        }

        Articulo::create($datosValidados);

        return redirect()->route('articulos.index')
                         ->with('exito', 'Artículo registrado correctamente en el inventario.');
    }

    // OPCIÓN 3: Listado general de todos los artículos con su categoría
    public function index()
    {
        $articulos = Articulo::with('categoria')->orderBy('id')->get();
        return view('articulos.index', compact('articulos'));
    }

    // OPCIÓN 4: Listado filtrado mediante campo SELECT HTML
    public function filtrar(Request $request)
    {
        $categorias = Categoria::orderBy('nombre')->get();
        $criterio = $request->input('criterio', 'todos');

        $consulta = Articulo::with('categoria');

        if ($criterio === 'stock_bajo') {
            $consulta->where('stock', '>', 0)->where('stock', '<', 5);
        } elseif ($criterio === 'sin_stock') {
            $consulta->where('stock', '=', 0);
        } elseif ($criterio === 'con_stock') {
            $consulta->where('stock', '>', 0);
        } elseif ($criterio === 'precio_economico') {
            $consulta->where('precio', '<', 100);
        } elseif ($criterio === 'precio_alto') {
            $consulta->where('precio', '>=', 300);
        } elseif (str_starts_with($criterio, 'cat_')) {
            $categoriaId = (int) str_replace('cat_', '', $criterio);
            $consulta->where('categoria_id', $categoriaId);
        }

        $articulos = $consulta->orderBy('id')->get();

        return view('articulos.filtrar', compact('articulos', 'categorias', 'criterio'));
    }

    // OPCIÓN 5 (Vista): Selección de artículo en SELECT para modificar o borrar
    public function gestionar(Request $request)
    {
        $articulos = Articulo::with('categoria')->orderBy('id')->get();
        $categorias = Categoria::orderBy('nombre')->get();

        $articuloSeleccionado = null;
        if ($request->filled('articulo_id')) {
            $articuloSeleccionado = Articulo::find($request->input('articulo_id'));
        }

        return view('articulos.gestionar', compact('articulos', 'categorias', 'articuloSeleccionado'));
    }

    // OPCIÓN 5 (Proceso Modificar): Actualizar artículo seleccionado
    public function update(Request $request, $id)
    {
        $articulo = Articulo::findOrFail($id);

        $datosValidados = $request->validate([
            'descripcion' => 'required|string|max:255',
            'precio' => 'required|numeric|min:0',
            'stock' => 'required|integer|min:0',
            'categoria_id' => 'required|exists:categorias,id',
        ]);

        $articulo->update($datosValidados);

        return redirect()->route('articulos.gestionar', ['articulo_id' => $articulo->id])
                         ->with('exito', 'Artículo actualizado correctamente.');
    }

    // OPCIÓN 5 (Proceso Borrar): Eliminar artículo seleccionado
    public function destroy($id)
    {
        $articulo = Articulo::findOrFail($id);
        $nombre = $articulo->descripcion;
        $articulo->delete();

        return redirect()->route('articulos.gestionar')
                         ->with('exito', "El artículo «{$nombre}» ha sido eliminado del inventario.");
    }
}
```

---

## 7. Vistas Blade (`resources/views/`)

Crea la carpeta `resources/views/layouts` y la carpeta `resources/views/articulos`.

### Plantilla Base: `resources/views/layouts/app.blade.php`
```html
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>TechStore IAW - Gestión de Artículos</title>
    <style>
        * { box-sizing: border-box; margin: 0; padding: 0; }
        body {
            font-family: system-ui, -apple-system, "Segoe UI", Roboto, Arial, sans-serif;
            background-color: #f1f5f9;
            color: #1e293b;
            display: flex;
            flex-direction: column;
            min-height: 100vh;
        }
        header {
            background-color: #0f172a;
            color: #ffffff;
            padding: 20px 32px;
            border-bottom: 4px solid #dc2626;
        }
        header h1 { font-size: 1.6rem; letter-spacing: -0.02em; }
        header p { color: #94a3b8; font-size: 0.9rem; margin-top: 4px; }

        nav {
            background-color: #1e293b;
            padding: 12px 32px;
            display: flex;
            flex-wrap: wrap;
            gap: 10px;
        }
        .nav-btn {
            display: inline-block;
            padding: 10px 16px;
            background-color: #334155;
            color: #f8fafc;
            text-decoration: none;
            font-weight: 600;
            font-size: 0.9rem;
            border-radius: 6px;
            border: 1px solid #475569;
            transition: background-color 0.15s;
        }
        .nav-btn:hover { background-color: #dc2626; border-color: #dc2626; }
        .nav-btn.activo { background-color: #dc2626; border-color: #ef4444; }

        main {
            flex: 1;
            max-width: 1050px;
            width: 100%;
            margin: 28px auto;
            padding: 0 20px;
        }
        .panel {
            background-color: #ffffff;
            border: 1px solid #cbd5e1;
            border-radius: 8px;
            padding: 24px 28px;
        }
        h2 {
            color: #0f172a;
            font-size: 1.35rem;
            margin-bottom: 16px;
            padding-bottom: 8px;
            border-bottom: 2px solid #e2e8f0;
        }

        .alerta-exito {
            background-color: #dcfce7;
            border-left: 4px solid #16a34a;
            color: #166534;
            padding: 12px 16px;
            border-radius: 4px;
            margin-bottom: 18px;
            font-weight: 600;
        }
        .alerta-error {
            background-color: #fee2e2;
            border-left: 4px solid #dc2626;
            color: #991b1b;
            padding: 12px 16px;
            border-radius: 4px;
            margin-bottom: 18px;
        }
        .alerta-error ul { margin-left: 20px; margin-top: 4px; }

        .form-grupo { margin-bottom: 16px; }
        label { display: block; font-weight: 600; margin-bottom: 6px; color: #334155; }
        input[type="text"], input[type="number"], select {
            width: 100%;
            padding: 10px 12px;
            border: 1px solid #94a3b8;
            border-radius: 6px;
            font-size: 0.95rem;
            background-color: #ffffff;
        }
        input:focus, select:focus { outline: none; border-color: #dc2626; }

        .btn {
            padding: 10px 18px;
            border: none;
            border-radius: 6px;
            font-weight: 600;
            font-size: 0.95rem;
            cursor: pointer;
            color: #ffffff;
        }
        .btn-primario { background-color: #dc2626; }
        .btn-primario:hover { background-color: #b91c1c; }
        .btn-secundario { background-color: #0f172a; }
        .btn-secundario:hover { background-color: #334155; }
        .btn-peligro { background-color: #991b1b; }
        .btn-peligro:hover { background-color: #7f1d1d; }

        table { width: 100%; border-collapse: collapse; margin-top: 12px; }
        th, td { padding: 11px 14px; border: 1px solid #cbd5e1; text-align: left; }
        th { background-color: #0f172a; color: #ffffff; font-size: 0.9rem; }
        tr:nth-child(even) { background-color: #f8fafc; }

        .etiqueta-cat {
            background-color: #e0f2fe;
            color: #0369a1;
            padding: 3px 8px;
            border-radius: 4px;
            font-size: 0.85rem;
            font-weight: 600;
        }
        .stock-cero { color: #dc2626; font-weight: 700; }
        .stock-ok { color: #15803d; font-weight: 700; }

        footer {
            background-color: #0f172a;
            color: #cbd5e1;
            text-align: center;
            padding: 16px;
            font-size: 0.9rem;
            margin-top: auto;
            border-top: 3px solid #dc2626;
        }
    </style>
</head>
<body>
    <header>
        <h1>TechStore IAW — Gestión de Artículos de Informática</h1>
        <p>Aplicación Web desarrollada con Laravel &amp; PHP | Módulo: Implantación de Aplicaciones Web</p>
    </header>

    <nav>
        <a href="{{ route('inicio') }}" class="nav-btn {{ request()->routeIs('inicio') ? 'activo' : '' }}">
            1. Inicio
        </a>
        <a href="{{ route('articulos.create') }}" class="nav-btn {{ request()->routeIs('articulos.create') ? 'activo' : '' }}">
            2. Entrada de Datos
        </a>
        <a href="{{ route('articulos.index') }}" class="nav-btn {{ request()->routeIs('articulos.index') ? 'activo' : '' }}">
            3. Listado General
        </a>
        <a href="{{ route('articulos.filtrar') }}" class="nav-btn {{ request()->routeIs('articulos.filtrar') ? 'activo' : '' }}">
            4. Listado Filtrado
        </a>
        <a href="{{ route('articulos.gestionar') }}" class="nav-btn {{ request()->routeIs('articulos.gestionar') ? 'activo' : '' }}">
            5. Modificar / Borrar
        </a>
    </nav>

    <main>
        @if(session('exito'))
            <div class="alerta-exito">{{ session('exito') }}</div>
        @endif

        @if($errors->any())
            <div class="alerta-error">
                <strong>Se han producido errores en el formulario:</strong>
                <ul>
                    @foreach($errors->all() as $error)
                        <li>{{ $error }}</li>
                    @endforeach
                </ul>
            </div>
        @endif

        <div class="panel">
            @yield('contenido')
        </div>
    </main>

    <footer>
        Desarrollado por: <strong>[Tu Nombre y Apellidos]</strong> — Implantación de Aplicaciones Web (Laravel)
    </footer>
</body>
</html>
```

---

### Vista Opción 1: `resources/views/articulos/inicio.blade.php`
```html
@extends('layouts.app')

@section('contenido')
    <h2>Bienvenido al Sistema de Gestión de Inventario Informático</h2>
    <p style="margin-bottom: 16px; line-height: 1.6;">
        Esta aplicación permite administrar el catálogo de productos tecnológicos de la tienda,
        organizados mediante una relación <strong>uno a muchos (1:N)</strong> con su tabla de categorías.
    </p>

    <table>
        <thead>
            <tr>
                <th>Indicador del Sistema</th>
                <th>Valor Actual en Base de Datos</th>
            </tr>
        </thead>
        <tbody>
            <tr>
                <td><strong>Artículos Registrados</strong></td>
                <td>{{ $totalArticulos }} productos</td>
            </tr>
            <tr>
                <td><strong>Categorías Disponibles</strong></td>
                <td>{{ $totalCategorias }} categorías</td>
            </tr>
            <tr>
                <td><strong>Unidades Totales en Almacén</strong></td>
                <td>{{ $stockTotal }} unidades</td>
            </tr>
        </tbody>
    </table>

    <h3 style="margin-top: 22px; margin-bottom: 10px;">Guía rápida de opciones disponibles:</h3>
    <ul style="margin-left: 20px; line-height: 1.7;">
        <li><strong>1. Inicio:</strong> Muestra esta pantalla principal de bienvenida y resumen.</li>
        <li><strong>2. Entrada de Datos:</strong> Formulario para dar de alta nuevos artículos informáticos asociándolos a una categoría.</li>
        <li><strong>3. Listado General:</strong> Tabla completa con todos los artículos y la categoría a la que pertenece cada uno.</li>
        <li><strong>4. Listado Filtrado:</strong> Permite filtrar productos por categoría, nivel de stock o rango de precio mediante un selector.</li>
        <li><strong>5. Modificar / Borrar:</strong> Permite seleccionar cualquier artículo existente para actualizar sus datos o eliminarlo.</li>
    </ul>
@endsection
```

---

### Vista Opción 2: `resources/views/articulos/create.blade.php`
```html
@extends('layouts.app')

@section('contenido')
    <h2>Entrada de Datos — Nuevo Artículo Informático</h2>

    <form action="{{ route('articulos.store') }}" method="POST">
        @csrf

        <div class="form-grupo">
            <label for="id">ID del Artículo (Opcional — dejar vacío para asignación automática):</label>
            <input type="number" name="id" id="id" value="{{ old('id') }}" min="1" placeholder="Ej: 101">
        </div>

        <div class="form-grupo">
            <label for="descripcion">Descripción del Artículo:</label>
            <input type="text" name="descripcion" id="descripcion" value="{{ old('descripcion') }}" required placeholder="Ej: Procesador AMD Ryzen 7 7800X3D">
        </div>

        <div class="form-grupo">
            <label for="categoria_id">Categoría del Producto (Relación 1:N):</label>
            <select name="categoria_id" id="categoria_id" required>
                <option value="">-- Selecciona una categoría --</option>
                @foreach($categorias as $cat)
                    <option value="{{ $cat->id }}" {{ old('categoria_id') == $cat->id ? 'selected' : '' }}>
                        [{{ $cat->codigo }}] {{ $cat->nombre }}
                    </option>
                @endforeach
            </select>
        </div>

        <div class="form-grupo">
            <label for="precio">Precio Unitario (€):</label>
            <input type="number" step="0.01" name="precio" id="precio" value="{{ old('precio') }}" min="0" required placeholder="Ej: 389.95">
        </div>

        <div class="form-grupo">
            <label for="stock">Stock Disponible (Unidades):</label>
            <input type="number" name="stock" id="stock" value="{{ old('stock') }}" min="0" required placeholder="Ej: 12">
        </div>

        <button type="submit" class="btn btn-primario">Guardar Artículo en Base de Datos</button>
    </form>
@endsection
```

---

### Vista Opción 3: `resources/views/articulos/index.blade.php`
```html
@extends('layouts.app')

@section('contenido')
    <h2>Listado General de Artículos</h2>

    @if($articulos->isEmpty())
        <p>No hay artículos registrados actualmente en la base de datos.</p>
    @else
        <table>
            <thead>
                <tr>
                    <th>ID</th>
                    <th>Descripción del Artículo</th>
                    <th>Categoría (Código - Nombre)</th>
                    <th>Precio (€)</th>
                    <th>Stock</th>
                </tr>
            </thead>
            <tbody>
                @foreach($articulos as $articulo)
                    <tr>
                        <td><strong>#{{ $articulo->id }}</strong></td>
                        <td>{{ $articulo->descripcion }}</td>
                        <td>
                            <span class="etiqueta-cat">
                                {{ $articulo->categoria->codigo }} - {{ $articulo->categoria->nombre }}
                            </span>
                        </td>
                        <td>{{ number_format($articulo->precio, 2, ',', '.') }} €</td>
                        <td>
                            @if($articulo->stock == 0)
                                <span class="stock-cero">0 uds. (Agotado)</span>
                            @else
                                <span class="stock-ok">{{ $articulo->stock }} uds.</span>
                            @endif
                        </td>
                    </tr>
                @endforeach
            </tbody>
        </table>
    @endif
@endsection
```

---

### Vista Opción 4: `resources/views/articulos/filtrar.blade.php`
```html
@extends('layouts.app')

@section('contenido')
    <h2>Listado Filtrado de Artículos</h2>

    <form action="{{ route('articulos.filtrar') }}" method="GET" style="margin-bottom: 20px;">
        <div class="form-grupo">
            <label for="criterio">Selecciona el criterio de filtrado:</label>
            <select name="criterio" id="criterio" onchange="this.form.submit()">
                <option value="todos" {{ $criterio === 'todos' ? 'selected' : '' }}>
                    Mostrar todos los artículos
                </option>

                <optgroup label="Filtrar por Categoría">
                    @foreach($categorias as $cat)
                        <option value="cat_{{ $cat->id }}" {{ $criterio === 'cat_' . $cat->id ? 'selected' : '' }}>
                            Categoría: [{{ $cat->codigo }}] {{ $cat->nombre }}
                        </option>
                    @endforeach
                </optgroup>

                <optgroup label="Filtrar por Disponibilidad (Stock)">
                    <option value="con_stock" {{ $criterio === 'con_stock' ? 'selected' : '' }}>
                        Artículos disponibles (Stock &gt; 0)
                    </option>
                    <option value="stock_bajo" {{ $criterio === 'stock_bajo' ? 'selected' : '' }}>
                        Stock bajo (Menos de 5 unidades)
                    </option>
                    <option value="sin_stock" {{ $criterio === 'sin_stock' ? 'selected' : '' }}>
                        Artículos agotados (Stock = 0)
                    </option>
                </optgroup>

                <optgroup label="Filtrar por Rango de Precio">
                    <option value="precio_economico" {{ $criterio === 'precio_economico' ? 'selected' : '' }}>
                        Económicos (Menos de 100 €)
                    </option>
                    <option value="precio_alto" {{ $criterio === 'precio_alto' ? 'selected' : '' }}>
                        Gama Alta (300 € o más)
                    </option>
                </optgroup>
            </select>
        </div>
        <button type="submit" class="btn btn-secundario">Aplicar Filtro</button>
    </form>

    <p style="margin-bottom: 10px;"><strong>Resultados encontrados:</strong> {{ $articulos->count() }} artículos.</p>

    @if($articulos->isEmpty())
        <p>No existen artículos que cumplan el criterio seleccionado.</p>
    @else
        <table>
            <thead>
                <tr>
                    <th>ID</th>
                    <th>Descripción</th>
                    <th>Categoría</th>
                    <th>Precio (€)</th>
                    <th>Stock</th>
                </tr>
            </thead>
            <tbody>
                @foreach($articulos as $articulo)
                    <tr>
                        <td><strong>#{{ $articulo->id }}</strong></td>
                        <td>{{ $articulo->descripcion }}</td>
                        <td>
                            <span class="etiqueta-cat">
                                {{ $articulo->categoria->codigo }} - {{ $articulo->categoria->nombre }}
                            </span>
                        </td>
                        <td>{{ number_format($articulo->precio, 2, ',', '.') }} €</td>
                        <td>{{ $articulo->stock }} uds.</td>
                    </tr>
                @endforeach
            </tbody>
        </table>
    @endif
@endsection
```

---

### Vista Opción 5 (Mejora): `resources/views/articulos/gestionar.blade.php`
```html
@extends('layouts.app')

@section('contenido')
    <h2>Modificar o Borrar Artículos (Mejora)</h2>

    <!-- Selector HTML para elegir el artículo -->
    <form action="{{ route('articulos.gestionar') }}" method="GET" style="margin-bottom: 24px;">
        <div class="form-grupo">
            <label for="articulo_id">Elige el artículo que deseas modificar o eliminar:</label>
            <select name="articulo_id" id="articulo_id" onchange="this.form.submit()">
                <option value="">-- Selecciona un artículo de la lista --</option>
                @foreach($articulos as $art)
                    <option value="{{ $art->id }}" {{ (request('articulo_id') == $art->id) ? 'selected' : '' }}>
                        ID #{{ $art->id }} — {{ $art->descripcion }} ({{ $art->categoria->nombre }})
                    </option>
                @endforeach
            </select>
        </div>
        <button type="submit" class="btn btn-secundario">Cargar Datos del Artículo</button>
    </form>

    @if($articuloSeleccionado)
        <hr style="margin: 20px 0; border: 0; border-top: 1px solid #cbd5e1;">
        <h3 style="margin-bottom: 14px;">Editando Artículo #{{ $articuloSeleccionado->id }}</h3>

        <!-- Formulario para MODIFICAR (PUT) -->
        <form action="{{ route('articulos.update', $articuloSeleccionado->id) }}" method="POST" style="margin-bottom: 18px;">
            @csrf
            @method('PUT')

            <div class="form-grupo">
                <label for="descripcion">Descripción:</label>
                <input type="text" name="descripcion" id="descripcion" value="{{ old('descripcion', $articuloSeleccionado->descripcion) }}" required>
            </div>

            <div class="form-grupo">
                <label for="categoria_id">Categoría:</label>
                <select name="categoria_id" id="categoria_id" required>
                    @foreach($categorias as $cat)
                        <option value="{{ $cat->id }}" {{ $articuloSeleccionado->categoria_id == $cat->id ? 'selected' : '' }}>
                            [{{ $cat->codigo }}] {{ $cat->nombre }}
                        </option>
                    @endforeach
                </select>
            </div>

            <div class="form-grupo">
                <label for="precio">Precio (€):</label>
                <input type="number" step="0.01" name="precio" id="precio" value="{{ old('precio', $articuloSeleccionado->precio) }}" min="0" required>
            </div>

            <div class="form-grupo">
                <label for="stock">Stock (Unidades):</label>
                <input type="number" name="stock" id="stock" value="{{ old('stock', $articuloSeleccionado->stock) }}" min="0" required>
            </div>

            <button type="submit" class="btn btn-primario">Guardar Modificaciones</button>
        </form>

        <!-- Formulario para BORRAR (DELETE) -->
        <form action="{{ route('articulos.destroy', $articuloSeleccionado->id) }}" method="POST">
            @csrf
            @method('DELETE')
            <button type="submit" class="btn btn-peligro">Eliminar Artículo Definitivamente</button>
        </form>
    @endif
@endsection
```

---

## 8. Ejecución Final

Una vez colocados todos los archivos en sus carpetas correspondientes, ejecuta desde `~/tienda-informatica`:

```bash
php artisan config:clear
php artisan migrate --seed
php artisan serve
```

Abre tu navegador y entra en **`http://127.0.0.1:8000`** (asegurándote de utilizar `http://` y no `https://`).