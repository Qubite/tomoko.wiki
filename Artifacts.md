# Artifacts

All artifacts related to Tomoko library can be found in io.qubite.tomoko group.

## tomoko

Is the core artifact. It contains all important classes. Patcher, PatcherFactory, TreeSpecificationDSL - everything is included.

However in most cases you want to use one of the following artifacts.

## tomoko-jackson

Inside you will find a class called PatchFactory responsible for parsing patch request JSON to the format required by the Patcher class. It explicitly depends on the tomoko artifact.

## tomoko-gson

Plays essentially the same role as tomoko-jackson. The only difference is that it uses Gson instead of Jackson to parse requests.

## Other JSON parsing libraries

In case you are using a different JSON parsing library then feel free to create an issue on GitHub. Pull requests are welcomed as well.