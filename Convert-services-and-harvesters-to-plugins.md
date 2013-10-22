Requires extending the spring work to define plugins for services and harvesters and break them out into separate modules.  For services we could split some of them into separate modules like, statistics, region, thesaurus, etc...

Develop and testing of new harvesters will be much easier after this improvement. This is a refactoring that, although it will not lead on improvements on a user point of view, will simplify the maintenance of the code.

After this refactoring, new services can be added as maven dependencies, which can lead to easier development and customization of services.