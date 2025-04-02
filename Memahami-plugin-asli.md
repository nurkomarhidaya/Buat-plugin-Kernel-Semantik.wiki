Plugin adalah komponen kunci dari Semantic Kernel SDK. Plugin memungkinkan Anda untuk merangkum fungsi Anda ke dalam koleksi yang dapat digunakan oleh AI. Di balik layar, Semantic Kernel menggunakan pemanggilan fungsi untuk melakukan perencanaan dan memanggil kode Anda. LLM (Large Language Model) dapat meminta fungsi tertentu dan Semantic Kernel akan merutekan permintaan ke fungsi yang sesuai dalam kode Anda. Hasilnya dikembalikan ke LLM sehingga dapat menghasilkan respons akhir.

# Membuat plugin

Agar Kernel Semantik dapat merutekan permintaan dengan benar ke fungsi Anda, plugin yang Anda buat harus menyertakan detail yang menjelaskan perilaku fungsi. Detailnya perlu ditulis dengan cara yang dapat dipahami oleh AI. Input, output, dan efek samping fungsi harus dijelaskan sehingga AI dapat menggunakan fungsi tersebut. Untuk membuat fungsi plugin, Anda menambahkan atribut berikut ke fungsi Anda: , , dan jika ada data yang dikembalikan dari fungsi tersebut. Berikut adalah contoh plugin manajemen tugas dengan fungsi dan deskripsinya:KernelFunctionDescriptionreturn

C#
```
using System.ComponentModel;
using Microsoft.SemanticKernel;

public class TaskManagementPlugin
{
    // Mock data for the tasks
    private readonly List<TaskModel> tasks = new()
    {
        new TaskModel { Id = 1, Title = "Design homepage", Description = "Create a modern homepage layout", Status = "In Progress", Priority = "High" },
        new TaskModel { Id = 2, Title = "Fix login bug", Description = "Resolve the issue with login sessions timing out", Status = "To Do", Priority = "Critical" },
        new TaskModel { Id = 3, Title = "Update documentation", Description = "Improve API reference for developers", Status = "Completed", Priority = "Medium" }
    };

    [KernelFunction("complete_task")]
    [Description("Updates the status of the specified task to Completed")]
    [return: Description("The updated task; will return null if the task does not exist")]
    public TaskModel? CompleteTask(int id)
    {
        var task = tasks.FirstOrDefault(task => task.Id == id);

        if (task == null)
        {
            return null;
        }

        task.Status = "Completed";

        return task;
    }
}
```

Dalam contoh ini, ada fungsi sederhana yang menandai tugas sebagai selesai. Untuk memanggil fungsi Anda, Anda perlu menambahkan plugin ke kernel menggunakan . Ini akan memberi kernel akses ke fungsi plugin. Setelah itu, Anda dapat memanggil fungsi menggunakan metode ini.CompleteTaskPlugins.AddFromTypeInvokeAsync

C#
```
var builder = new KernelBuilder();
Kernel kernel = builder.Build();

// Add the plugin to the kernel
kernel.Plugins.AddFromType<TaskManagementPlugin>("TaskManagement");

// Invoke the function
var arguments = new KernelArguments { ["id"] = id };
var updatedTask = await kernel.InvokeAsync("TaskManagement", "complete_task", arguments);
```

Menggunakan fungsi plugin memungkinkan agen Anda melakukan tugas di luar kemampuan LLM biasa, seperti mengelola data, berinteraksi dengan sistem eksternal, atau menangani logika bisnis tertentu. Modularitas plugin memudahkan untuk menambahkan fungsionalitas baru ke agen Anda tanpa memodifikasi logika inti. Pendekatan ini membuat kode Anda teratur, dapat digunakan kembali, dan lebih mudah dipelihara.

# Memanggil fungsi secara otomatis

Semantic Kernel SDK memungkinkan LLM untuk secara otomatis memanggil fungsi plugin Anda. Memanggil fungsi secara otomatis memungkinkan aplikasi Anda merespons input pengguna dengan lebih cerdas. Alih-alih memerlukan perintah eksplisit untuk memicu tindakan tertentu, AI dapat menentukan fungsi yang sesuai untuk dipanggil berdasarkan permintaan pengguna. Ini meningkatkan pengalaman pengguna dengan membuat interaksi lebih alami dan mengurangi kebutuhan akan instruksi yang tepat.

Untuk mengaktifkan fungsi dipanggil secara otomatis, Anda harus mengatur properti objek ke . Setelah itu, perintah pengguna akan dapat memicu fungsi plugin Anda.FunctionChoiceBehaviorOpenAIPromptExecutionSettingsAuto()

Misalkan berisi fungsi:TaskManagementPluginGetCriticalTasks

C#
```
[KernelFunction("get_critical_tasks")]
[Description("Gets a list of all tasks marked as 'Critical' priority")]
[return: Description("A list of critical tasks")]
public List<TaskModel> GetCriticalTasks()
{
        // Filter tasks with "Critical" priority
        return tasks.Where(task => task.Priority.Equals("Critical", StringComparison.OrdinalIgnoreCase)).ToList();
}
```
Pengguna dapat memicu fungsi ini dengan prompt ke LLM. Misalnya:

C#
```
// Build the kernel
Kernel kernel = builder.Build();
var chatCompletionService = kernel.GetRequiredService<IChatCompletionService>();

// Add the plugin
kernel.Plugins.AddFromType<TaskManagementPlugin>("TaskManagement");

// Enable planning
OpenAIPromptExecutionSettings openAIPromptExecutionSettings = new() 
{
    FunctionChoiceBehavior = FunctionChoiceBehavior.Auto()
};

// Create a history store the conversation
var history = new ChatHistory();
history.AddUserMessage("What are all of the critical tasks?");

// Get the response from the AI
var result = await chatCompletionService.GetChatMessageContentAsync(
   history,
   executionSettings: openAIPromptExecutionSettings,
   kernel: kernel);

// Print the results
Console.WriteLine("Assistant: " + result);
```

Output dari kode ini akan mirip dengan teks berikut:

Hasil
```
Assistant: The only critical task is "Fix login bug". The task is currently in the "To Do" status and its description is "Resolve the issue with login sessions timing out".
```

Perhatikan bahwa hasil fungsi diteruskan ke LLM dan respons yang dihasilkan dikembalikan. Pemanggilan fungsi otomatis membuat aplikasi Anda lebih cerdas dan lebih ramah pengguna. Fitur ini dapat meningkatkan kegunaan dan kemampuan beradaptasi solusi Anda secara keseluruhan.

# Jadikan plugin ramah AI

Untuk meningkatkan kemampuan LLM untuk memahami dan memanfaatkan fungsi plugin Anda, pertimbangkan pedoman berikut:

* Gunakan nama fungsi deskriptif dan ringkas

   Nama yang dengan jelas menyampaikan tujuan fungsi akan membantu model memahami kapan harus memanggil fungsi. Hindari menggunakan singkatan atau akronim untuk mempersingkat nama fungsi. DescriptionAttribute meningkatkan konsumsi token, jadi gunakan untuk memberikan konteks dan instruksi bila diperlukan.

* Meminimalkan parameter fungsi

   Batasi jumlah parameter fungsi dan gunakan jenis primitif jika memungkinkan. Pendekatan ini mengurangi konsumsi token dan menyederhanakan tanda tangan fungsi, sehingga memudahkan LLM untuk mencocokkan parameter fungsi secara efektif.

* Beri nama parameter fungsi dengan jelas

   Gunakan nama parameter deskriptif yang memperjelas tujuannya. Nama parameter membantu LLM menetapkan nilai yang akurat, jadi hindari menggunakan singkatan atau akronim untuk mempersingkat nama parameter.

Plugin di Semantic Kernel SDK memudahkan untuk memperluas kemampuan aplikasi AI Anda. Mereka memungkinkan fungsi Anda berinteraksi dengan mulus dengan LLM, baik yang dipanggil secara manual atau otomatis, menciptakan pengalaman yang lebih cerdas dan lebih ramah pengguna. Dengan mengikuti praktik terbaik untuk penamaan dan penataan plugin, Anda memastikan AI dapat menggunakan fungsi Anda secara efektif, menjaga kode Anda tetap teratur dan dapat beradaptasi dengan kebutuhan di masa mendatang.

