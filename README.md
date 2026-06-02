# REPOSITORIOA
Repositorio usado en curso de Git
🍰 Dulce Delirio - Pastelería en Línea ✨

¡Bienvenido al repositorio oficial del proyecto Dulce Delirio! Este sistema es una plataforma de comercio electrónico para una pastelería en línea, desarrollada utilizando el framework web Django.

🛠️ Tecnologías Utilizadas

En este proyecto se integraron las siguientes herramientas y tecnologías:

📌 Índice Interactivo

📖 Introducción

💻 Desarrollo

Modelos de la Base de Datos

Views (Vistas del Sistema)

URLs del Sistema

🔀 Tipo de Relaciones

🗄️ Diseño de la Base de Datos

🛡️ Administración del Sistema

📥 Entrada de Datos

📤 Actualización de Datos

🗑️ Eliminación de Datos

⚙️ Funcionamiento de los Views y sus Interacciones

📈 Integración del Sistema (MVT)

📝 Conclusiones Finales

📖 Introducción

El objetivo de este proyecto fue aplicar los conocimientos adquiridos a lo largo del parcial para construir una plataforma web funcional. Decidimos enfocarlo en una pastelería, la cual funciona básicamente como una tienda online utilizando varios modelos de Django para almacenar información de clientes, precios, existencias y las actividades del administrador.

Este proyecto tiene como objetivo aplicar las relaciones en Python de uno a uno, uno a muchos y muchos a muchos, para demostrar el aprendizaje y rendimiento que tuvimos en esta materia a lo largo del semestre. Uno de los propósitos principales es comercializar y promocionar distintos postres de manera online, satisfaciendo los antojos de los clientes y facilitando su proceso de pedido.

El propósito es mostrar a los clientes la autenticidad y el sabor tan único de los postres, al igual que la originalidad de una pastelería en línea.

Características Clave

Catálogo de productos: Venta de repostería organizada por categorías, sabores, tamaños y precios.

Control de alérgenos: Información detallada de ingredientes para advertir a clientes sobre alergias.

Carrito interactivo: Sistema dinámico para añadir, modificar o remover productos antes del pago.

Pasarela de pago simulada: Opciones de pago con tarjeta, efectivo o transferencia bancaria.

Panel de administración: Control total de inventario y pedidos para el administrador.

Herramientas de Desarrollo

Tecnología / Herramienta

Uso dentro del proyecto

Python

Lenguaje de programación principal utilizado para desarrollar toda la lógica del sistema y el funcionamiento del backend.

Django 5.2

Framework utilizado para crear la aplicación web, administrar modelos, vistas, URLs, formularios y el panel administrativo.

Visual Studio Code

Editor de código utilizado para programar, organizar y ejecutar el proyecto de manera eficiente.

GitHub

Plataforma utilizada para almacenar el repositorio del proyecto, guardar avances y realizar control de versiones del código.

HTML

Lenguaje utilizado para crear la estructura visual de las páginas web del sistema.

CSS

Utilizado para diseñar y dar estilos visuales a la interfaz de la pastelería.

Bootstrap

Framework de diseño utilizado para crear interfaces más modernas, organizadas y adaptables de forma responsiva.

SQLite

Base de datos por defecto utilizada para almacenar la información de usuarios, productos, pedidos, reseñas y pagos.

💻 Desarrollo

Modelos de la Base de Datos

Se utilizaron diferentes modelos dentro de la base de datos, los cuales permiten guardar y organizar la información de manera más sencilla. Cada modelo tiene su función en el sistema, ayudando a conectar y procesar los datos correctamente.

1. Modelo User

class User(AbstractUser):
    # Hereda de AbstractUser para el control de autenticación


Guarda la información de los usuarios registrados. Cuenta con una opción personalizada para identificar si es un cliente común o un administrador/vendedor, además de almacenar credenciales de forma segura.

2. Modelo Category

class Category(models.Model):
    name = models.CharField(max_length=100, verbose_name="Nombre de la categoría")


Organiza los postres dentro de la tienda en categorías lógicas, facilitando la búsqueda por parte del cliente.

3. Modelo Ingredient

class Ingredient(models.Model):
    name = models.CharField(max_length=100, verbose_name="Nombre del ingrediente")
    is_allergen = models.BooleanField(default=False, verbose_name="¿Es alérgeno?")
    allergen_type = models.CharField(
        max_length=100,
        blank=True,
        verbose_name="Tipo de alérgeno",
        help_text="Ej: Gluten, Lácteos, Huevo, Frutos secos, etc."
    )


Permite un control de alérgenos indicando si el ingrediente posee algún compuesto peligroso para personas alérgicas.

4. Modelo Product

class Product(models.Model):
    name = models.CharField(max_length=150, verbose_name="Nombre del producto")
    description = models.TextField(verbose_name="Descripción")
    image = models.ImageField(upload_to='upload/', blank=True, null=True, verbose_name="Imagen")
    price = models.DecimalField(max_digits=10, decimal_places=2, verbose_name="Precio")
    stock = models.PositiveIntegerField(default=0, verbose_name="Existencia")
    size = models.CharField(max_length=3, choices=SIZE_CHOICES, default='MD', verbose_name="Tamaño")
    flavor = models.CharField(max_length=100, verbose_name="Sabor")


El modelo central del proyecto, responsable de registrar las propiedades y multimedia de cada pastel o postre.

5. Modelo Review

class Review(models.Model):
    product = models.ForeignKey(Product, on_delete=models.CASCADE, related_name='reviews')
    user = models.ForeignKey(User, on_delete=models.CASCADE, related_name='reviews')
    rating = models.PositiveSmallIntegerField(validators=[MinValueValidator(1), MaxValueValidator(5)])
    comment = models.TextField()
    created_at = models.DateTimeField(auto_now_add=True)


Almacena las calificaciones (1 al 5 estrellas) y comentarios dejados por los clientes en cada producto.

6. Modelo Cart

class Cart(models.Model):
    user = models.ForeignKey(User, on_delete=models.CASCADE)
    created_at = models.DateTimeField(auto_now_add=True)


Asocia una sesión de carrito activa a un usuario para agrupar sus intenciones de compra.

7. Modelo CartItem

class CartItem(models.Model):
    cart = models.ForeignKey(Cart, on_delete=models.CASCADE)
    product = models.ForeignKey(Product, on_delete=models.CASCADE)
    quantity = models.PositiveIntegerField(default=1)


Establece la cantidad seleccionada de un producto específico dentro del carrito.

Views (Vistas del Sistema)

Las vistas controlan las operaciones lógicas y deciden qué información mostrar en las plantillas HTML.

Vista Home

def home(request):
    # Filtros de búsqueda avanzados
    query = request.GET.get('q')
    flavor_query = request.GET.get('flavor')
    category_id = request.GET.get('category')
    size_filter = request.GET.get('size')
    ingredient_filter = request.GET.get('ingredient')

    products = Product.objects.all()

    if query:
        products = products.filter(Q(name__icontains=query) | Q(description__icontains=query))
    if flavor_query:
        products = products.filter(flavor__icontains=flavor_query)
    if category_id:
        products = products.filter(categories__id=category_id)
    if size_filter:
        products = products.filter(size=size_filter)
    if ingredient_filter:
        products = products.filter(ingredients__id=ingredient_filter)


Despliega la página de inicio interactiva con barra de búsqueda y filtros detallados.

Vista Register / Login_view / Logout_view

# Gestionan de forma segura el registro de nuevos usuarios, inicio y cierre de sesiones.


Vista Dashboard

def dashboard(request):
    products = Product.objects.filter(owner=request.user).prefetch_related('reviews', 'ingredients')
    total_products = products.count()
    total_reviews = Review.objects.filter(product__owner=request.user).count()
    avg_rating = Review.objects.filter(product__owner=request.user).aggregate(avg=Avg('rating'))['avg'] or 0


Permite a los administradores visualizar métricas de rendimiento, inventario actual y calificaciones recibidas.

Funciones CRUD Adicionales

Product Create / Update / Delete: Permiten la manipulación completa de productos.

Cart Detail / Add / Remove / Update: Gestionan los cambios en el carrito de compras en tiempo real.

Checkout & Payment: Simula pagos seguros limpiando la sesión del carrito tras una compra exitosa.

URLs del Sistema

Define las rutas que comunican las peticiones del navegador con las vistas de la aplicación:

# pastelería/urls.py
from django.urls import path
from . import views

urlpatterns = [
    path('', views.home, name='home'),
    path('register/', views.register, name='register'),
    path('login/', views.login_view, name='login'),
    path('logout/', views.logout_view, name='logout'),
    path('dashboard/', views.dashboard, name='dashboard'),
    path('products/create/', views.product_create, name='product_create'),
    path('products/<uuid:pk>/edit/', views.product_update, name='product_update'),
    path('products/<uuid:pk>/delete/', views.product_delete, name='product_delete'),
    path('products/<uuid:pk>/', views.product_detail, name='product_detail'),
    path('cart/', views.cart_detail, name='cart_detail'),
    path('cart/add/<uuid:product_id>/', views.add_to_cart, name='add_to_cart'),
    path('cart/remove/<uuid:item_id>/', views.remove_from_cart, name='remove_from_cart'),
    path('cart/update/<uuid:item_id>/', views.update_cart_item, name='update_cart_item'),
    path('checkout/', views.checkout, name='checkout'),
    path('order/<uuid:order_id>/', views.order_confirmation, name='order_confirmation'),
]


🔀 Tipo de Relaciones

El proyecto utiliza un fuerte esquema relacional para asegurar el correcto flujo de información entre entidades:

1. Relaciones Uno a Muchos (ForeignKey)

Utilizadas cuando un registro es propiedad de otro o está directamente subordinado:

User $\rightarrow$ Product: Un vendedor gestiona muchos productos.

User $\rightarrow$ Review: Un usuario puede escribir múltiples reseñas.

User $\rightarrow$ Order: Un cliente puede generar múltiples pedidos.

Product $\rightarrow$ Review: Un producto agrupa múltiples opiniones de clientes.

# Ejemplo de relación Uno a Muchos
owner = models.ForeignKey(
    User,
    on_delete=models.CASCADE,
    related_name='products',
    verbose_name="Vendedor"
)


2. Relaciones Muchos a Muchos (ManyToManyField)

Utilizadas cuando múltiples entidades pueden interconectarse de forma bidireccional:

Product $\leftrightarrow$ Category: Un postre puede tener muchas categorías y viceversa.

Product $\leftrightarrow$ Ingredient: Un postre tiene varios ingredientes y cada ingrediente se comparte entre varias recetas.

# Ejemplo de relación Muchos a Muchos
ingredients = models.ManyToManyField(
    Ingredient,
    related_name='products',
    verbose_name="Ingredientes",
    blank=True
)


🗄️ Diseño de la Base de Datos

El diseño de la base de datos se estructuró en base a un modelo relacional. Django interactúa con la base de datos a través de su potente ORM (Object-Relational Mapping), lo que permite consultar, modificar e insertar registros utilizando lenguaje Python directo en lugar de sentencias SQL crudas.

La base de datos SQLite almacena de forma ordenada y consistente los perfiles de usuario, catálogo de productos, las relaciones entre ingredientes alergénicos, el historial de comentarios de clientes y los pedidos listos para despacho.

🛡️ Administración del Sistema

Django proporciona una interfaz de administración nativa y segura. El archivo admin.py fue configurado meticulosamente para permitir a los administradores gestionar de manera visual toda la tienda:

# pastelería/admin.py
from django.contrib import admin
from .models import User, Category, Product, Cart, CartItem, Ingredient, Review, Order, Payment

@admin.register(User)
class UserAdmin(admin.ModelAdmin):
    list_display = ('username', 'email', 'is_seller')
    list_filter = ('is_seller',)
    search_fields = ('username', 'email')

@admin.register(Category)
class CategoryAdmin(admin.ModelAdmin):
    list_display = ('name',)
    search_fields = ('name',)

@admin.register(Ingredient)
class IngredientAdmin(admin.ModelAdmin):
    list_display = ('name', 'is_allergen', 'allergen_type')
    list_filter = ('is_allergen',)
    search_fields = ('name',)

class ReviewInline(admin.TabularInline):
    model = Review
    extra = 0
    readonly_fields = ('created_at',)

@admin.register(Product)
class ProductAdmin(admin.ModelAdmin):
    list_display = ('name', 'price', 'stock', 'size', 'flavor', 'is_available', 'owner')
    list_filter = ('categories', 'size', 'flavor', 'is_available')
    search_fields = ('name', 'flavor')
    filter_horizontal = ('ingredients',) # Vista horizontal interactiva
    inlines = [ReviewInline]
    fields = ('name', 'description', 'image', 'price', 'stock',
              'size', 'flavor', 'preparation_time', 'is_available',
              'categories', 'ingredients', 'owner')

@admin.register(Review)
class ReviewAdmin(admin.ModelAdmin):
    list_display = ('product', 'user', 'rating', 'created_at')
    list_filter = ('rating', 'created_at')


📥 Entrada de Datos

def product_create(request):
    form = ProductForm(request.POST or None, request.FILES or None)
    if form.is_valid():
        product = form.save(commit=False)
        product.owner = request.user
        product.save()


La carga de información se procesa de forma segura a través de formularios validados que previenen la entrada de datos corruptos o inyecciones maliciosas.

📤 Actualización de Datos

def product_update(request, pk):
    product = get_object_or_404(Product, pk=pk)
    form = ProductForm(request.POST or None, instance=product)
    if form.is_valid():
        form.save()


Los datos se pueden modificar en cualquier momento, permitiendo actualizar precios, imágenes del catálogo o variaciones en el stock de forma inmediata.

🗑️ Eliminación de Datos

def product_delete(request, pk):
    product = get_object_or_404(Product, pk=pk)
    product.delete()


Se cuenta con funciones de eliminación seguras asociadas al administrador, permitiendo dar de baja productos o limpiar registros que ya no sean válidos.

⚙️ Funcionamiento de los Views y sus Interacciones

Los views representan el núcleo inteligente de la plataforma. Actúan como el intermediario entre la base de datos (Modelos) y lo que ve el usuario final (Templates):

Interacción con URLs: Cada vista está asociada a una ruta única. Cuando el usuario accede a una URL, Django sabe qué función de vista debe ejecutar.

Interacción con Templates: La vista procesa la lógica, extrae los datos necesarios y los envía en un diccionario de contexto al archivo HTML para renderizar la página.

📈 Integración del Sistema

La arquitectura de Django sigue el patrón MVT (Model-View-Template). Este flujo de trabajo integrado funciona de la siguiente manera:

$$\text{Usuario (Navegador)} \rightarrow \text{URLs.py (Rutas)} \rightarrow \text{Views.py (Lógica)} \rightarrow \text{Models.py (Base de Datos)} \rightarrow \text{Templates (HTML/CSS)} \rightarrow \text{Pantalla}$$

Componente

Función Principal

Código Clave de Ejemplo

URLs

Recibe la URL y redirige a la vista.

path('ruta/', views.funcion, name='nombre')

Views

Procesa datos, consulta la base de datos y renderiza.

def funcion(request): return render(...)

Templates

Presenta los datos de manera amigable e interactiva.

{{ producto.name }} o {% for prod in products %}

📝 Conclusiones Finales

El desarrollo de este proyecto representó una experiencia práctica enriquecedora para comprender cómo se estructura y despliega una aplicación web real utilizando Django.

Logramos consolidar los conocimientos de programación, implementar bases de datos estructuradas mediante modelos interconectados, y diseñar interfaces de comercio electrónico dinámicas, seguras y adaptables, simulando el comportamiento de un negocio digital profesional.
