Example:

```java
import java.util.Arrays;
import java.util.List;

import org.jlab.clas.std.orchestrators.CloudOrchestrator;
import org.jlab.clas.std.orchestrators.LocalOrchestrator;
import org.jlab.clas.std.orchestrators.errors.OrchestratorError;

public class TestOrchestrator {

    public static void main(String[] args) {

        LocalOrchestrator.Builder lb = new LocalOrchestrator.Builder("services.yaml",
                                                                     "/tmp/input.ev");
        // set all optional parameters and build
        LocalOrchestrator lo = lb.withOutputFile("/tmp/output.ev")
                                 .withReportFrequency(200)
                                 .withThreads(8)
                                 .build();
        try {
            lo.run();
        } catch (OrchestratorError e) {
            e.printStackTrace();
        }


        List<String> files = Arrays.asList("one.ev", "two.ev");
        CloudOrchestrator.Builder cb = new CloudOrchestrator.Builder("services.yaml",
                                                                     files);
        // set all optional parameters and build
        CloudOrchestrator co = cb.setFrontEnd("10.2.9.1")
                                 .useFrontEnd()
                                 .withInputDirectory("/mnt/data/in")
                                 .withOutputDirectory("/mnt/data/out")
                                 .withStageDirectory("/dev/shm")
                                 .withMaxThreads(12)
                                 .withMaxNodes(4)
                                 .build();
        try {
            co.run();
        } catch (OrchestratorError e) {
            e.printStackTrace();
        }
    }
}
```