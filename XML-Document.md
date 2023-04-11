As of now, there exist 3 different 'Norms' for XML Documents used in the context of this API Server.
Documents that do not match the criteria described in this page are considered invalid.
The three types are:
- minimal XML Document
- full XML Document
- partial XML Document

# Full XML Document 
The full XML document is in general considered to be the XML document which contains everything that exists in the scope of
the according user. Meaning everything that is saved or should be saved has to be inside the full XML document. The entries are located in one `registry` node and there should only be one registry node. The registry node should have an version attribute and it's value is as of now supposed to be "1.0" (although it's not really used as of now) later there may also come a features attribute listing the features the registry requires or supports. Parallel to the registry node there may exist a `meta` node which can contain general info about the document. In case the meta node is used it should hold the version and features attributes as child nodes instead

# Minimal XML Document
Is simply a full XML Document but with an empty registry. Basically the minimal XML Document is an document only containing necessary items but holds no actual information

# Partial XML Document
The partial XML Document contains only a part of the full XML Document. This is useful when only one Element in the registry is really of interest. With partial Documents there is no `registry` allowed to exist, instead a `part` node exists which then contains the nodes that are to be used. Additionally a `meta` node is mandatory in the partial XML Document. The meta node is a sibling of the part node and contains information about the document itself and especially on important information otherwise missing (e.g. a list of all ID's existing in the full document so new IDs can be safely generated)