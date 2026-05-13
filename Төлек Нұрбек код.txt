import java.util.ArrayList;
import java.util.List;

interface TaskExportStrategy {
    void export(List<String> tasks);
}

public class TaskManager {
    private List<String> tasks;

    public TaskManager() {
        this.tasks = new ArrayList<>();
    }

    public void addTask(String task) {
        tasks.add(task);
    }

    public List<String> getTasks() {
        return new ArrayList<>(tasks);
    }

    public void removeTask(String task) {
        tasks.remove(task);
    }

    public void executeExport(TaskExportStrategy strategy) {
        strategy.export(tasks);
    }
}

class Main {
    public static void main(String[] args) {
        TaskManager manager = new TaskManager();
        manager.addTask("Есепті аяқтау");

        System.out.println("Тапсырмалар қосылды.");
    }
}