Perilaku periklanan fungsi dan pilihan fungsi memungkinkan pengembang untuk mengontrol bagaimana model AI mengakses dan memanggil fungsi eksternal selama eksekusi. Ini memungkinkan Anda menyesuaikan respons AI berdasarkan skenario tertentu, seperti mengintegrasikan dengan API untuk data real-time, membatasi fungsionalitas untuk privasi atau keamanan, atau meningkatkan relevansi respons dengan mempersempit fungsi yang tersedia. Dengan mengelola perilaku ini secara strategis, pengembang dapat mengoptimalkan kinerja aplikasi AI mereka.

# Fungsi Periklanan

Periklanan fungsi berarti menyediakan fungsi khusus untuk model AI sehingga dapat memanggilnya. Secara default, semua fungsi dari plugin terdaftar tersedia kecuali daftar fungsi disediakan secara eksplisit. Anda dapat mengiklankan semua fungsi terdaftar, membatasi ketersediaan untuk fungsi tertentu, atau menonaktifkan panggilan fungsi sepenuhnya untuk hanya mengandalkan alasan model bahasa.

# Mengiklankan Semua Fungsi

Dengan menggunakan , semua fungsi dari kelas yang ditentukan didaftarkan ke kernel. Model AI kemudian dapat secara otomatis memilih dari salah satu fungsi ini berdasarkan perintah.AddFromType

C#
```
using Microsoft.SemanticKernel;

IKernelBuilder builder = Kernel.CreateBuilder();
builder.AddOpenAIChatCompletion("<model-id>", "<api-key>");
builder.Plugins.AddFromType<WeatherForecastUtils>();
builder.Plugins.AddFromType<DateTimeUtils>();

Kernel kernel = builder.Build();

PromptExecutionSettings settings = new() { FunctionChoiceBehavior = FunctionChoiceBehavior.Auto() };

await kernel.InvokePromptAsync("What is the likely color of the sky in Boston?", new(settings));
```

# Mengiklankan Fungsi Pilihan

Alih-alih membuat semua fungsi tersedia, Anda dapat secara eksplisit memilih dan mengiklankan hanya yang diperlukan menggunakan . Pendekatan ini menawarkan lebih banyak kontrol dan membatasi fungsi yang dapat digunakan model.Plugins.GetFunction

C#
```
KernelFunction getWeatherForCity = kernel.Plugins.GetFunction("WeatherForecastUtils", "GetWeatherForCity");
KernelFunction getCurrentTime = kernel.Plugins.GetFunction("DateTimeUtils", "GetCurrentUtcDateTime");

PromptExecutionSettings settings = new() { FunctionChoiceBehavior = FunctionChoiceBehavior.Auto(functions: [getWeatherForCity, getCurrentTime]) };

await kernel.InvokePromptAsync("What is the likely color of the sky in Boston?", new(settings));
```

# Menonaktifkan Panggilan Fungsi

Anda dapat mencegah model AI memanggil fungsi apa pun Dengan mengatur untuk menggunakan daftar fungsi kosong. Melakukan ini memaksa model bahasa untuk memproses prompt sebagai gantinya.FunctionChoiceBehavior

C#
```
PromptExecutionSettings settings = new() { FunctionChoiceBehavior = FunctionChoiceBehavior.Auto(functions: []) };

await kernel.InvokePromptAsync("What is the likely color of the sky in Boston?", new(settings));
```

# Menggunakan Perilaku Pilihan Fungsi

Perilaku pilihan fungsi di Kernel Semantik memungkinkan pengembang untuk mengonfigurasi bagaimana fungsi diiklankan dan dipilih untuk dipanggil oleh model AI.

Kelas menyediakan tiga metode statis untuk mengonfigurasi perilaku ini:FunctionChoiceBehavior

* Otomatis: Model dapat memilih dari nol atau lebih fungsi.
* Diperlukan: Memaksa model untuk memilih setidaknya satu fungsi.
* Tidak ada: Mencegah model memilih fungsi apa pun.

# Perilaku Otomatis

Perilaku ini memungkinkan model untuk memilih nol atau lebih fungsi. Ini berguna untuk skenario di mana AI secara dinamis menentukan fungsi mana yang akan dipanggil.Auto

C#
```
PromptExecutionSettings settings = new() { FunctionChoiceBehavior = FunctionChoiceBehavior.Auto() };

await kernel.InvokePromptAsync("What is the likely color of the sky in Boston?", new(settings));
```

# Perilaku yang Diperlukan

Perilaku tersebut memaksakan model untuk memilih setidaknya satu fungsi. Ini berguna ketika fungsi tertentu harus dipanggil untuk mendapatkan data yang diperlukan.Required

C#
```
KernelFunction getWeatherForCity = kernel.Plugins.GetFunction("WeatherForecastUtils", "GetWeatherForCity");

PromptExecutionSettings settings = new() { FunctionChoiceBehavior = FunctionChoiceBehavior.Required(functions: [getWeatherForCity]) };

await kernel.InvokePromptAsync("What is the likely color of the sky in Boston?", new(settings));
```

# Tidak ada perilaku

Perilaku mencegah model memilih fungsi untuk pemanggilan. Sebaliknya, ini mensimulasikan pemilihan fungsi dan memberikan wawasan tentang fungsi mana yang akan dipilih.None

C#
```
PromptExecutionSettings settings = new() { FunctionChoiceBehavior = FunctionChoiceBehavior.None() };

await kernel.InvokePromptAsync("Specify which provided functions are needed to determine the sky’s color in Boston.", new(settings));
```

Perilaku pilihan fungsi memberi pengembang opsi fleksibel untuk mengontrol bagaimana fungsi diiklankan dan dipanggil oleh model AI. Dengan memahami dan memanfaatkan perilaku ini, Anda dapat menyempurnakan interaksi AI agar sesuai dengan persyaratan aplikasi tertentu.

