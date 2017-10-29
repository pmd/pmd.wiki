With PMD 6.0.0, all rules will be assigned to a primary category.
This has the following advantages:

*   Rules can be easier found and used
*   Reporting (and 3rd-party tools) can take advantage of
    the categories, e.g. provide statistics for rule violations per category.

## Status quo

The rules are organized in rulesets. The rulesets have a very loose definition (e.g. "basic") of which
rules belong to it.

## The categories

These are the proposed categories:

### Proposed PMD categories

**Note: This is for Java only - but other languages would use the same categories!**

We currently have 284 rules:

*   Error Prone / Bug Risk / Clarity / Correctness = `errorprone.xml`:
    *   [java-basic/JumbledIncrementer](https://pmd.github.io/pmd/pmd_rules_java_basic.html#jumbledincrementer)
    *   [java-basic/AvoidUsingOctalValues](https://pmd.github.io/pmd/pmd_rules_java_basic.html#avoidusingoctalvalues)
    *   [java-basic/AvoidBranchingStatementAsLastInLoop](https://pmd.github.io/pmd/pmd_rules_java_basic.html#avoidbranchingstatementaslastinloop)
    *   [java-basic/DontUseFloatTypeForLoopIndices](https://pmd.github.io/pmd/pmd_rules_java_basic.html#dontusefloattypeforloopindices)
    *   [java-controversial/AssignmentInOperand](https://pmd.github.io/pmd/pmd_rules_java_controversial.html#assignmentinoperand)
    *   [java-controversial/AvoidAccessibilityAlteration](https://pmd.github.io/pmd/pmd_rules_java_controversial.html#avoidaccessibilityalteration)
    *   [java-design/ConstructorCallsOverridableMethod](https://pmd.github.io/pmd/pmd_rules_java_design.html#constructorcallsoverridablemethod)
    *   [java-design/ReturnEmptyArrayRatherThanNull](https://pmd.github.io/pmd/pmd_rules_java_design.html#returnemptyarrayratherthannull)
    *   [java-strings/AvoidDuplicateLiterals](https://pmd.github.io/pmd/pmd_rules_java_strings.html#avoidduplicateliterals)
    *   [java-basic/ForLoopShouldBeWhileLoop](https://pmd.github.io/pmd/pmd_rules_java_basic.html#forloopshouldbewhileloop)
    *   [java-basic/UnconditionalIfStatement](https://pmd.github.io/pmd/pmd_rules_java_basic.html#unconditionalifstatement)
    *   [java-basic/AvoidMultipleUnaryOperators](https://pmd.github.io/pmd/pmd_rules_java_basic.html#avoidmultipleunaryoperators)
    *   [java-basic/ExtendsObject](https://pmd.github.io/pmd/pmd_rules_java_basic.html#extendsobject)
    *   [java-controversial/OneDeclarationPerLine](https://pmd.github.io/pmd/pmd_rules_java_controversial.html#onedeclarationperline)
    *   [java-controversial/AvoidLiteralsInIfCondition](https://pmd.github.io/pmd/pmd_rules_java_controversial.html#avoidliteralsinifcondition)
    *   [java-design/NonStaticInitializer](https://pmd.github.io/pmd/pmd_rules_java_design.html#nonstaticinitializer)
    *   [java-design/ConfusingTernary](https://pmd.github.io/pmd/pmd_rules_java_design.html#confusingternary)
    *   [java-design/UseCollectionIsEmpty](https://pmd.github.io/pmd/pmd_rules_java_design.html#usecollectionisempty)
    *   [java-migrating/ForLoopCanBeForeach](https://pmd.github.io/pmd/pmd_rules_java_migrating.html#forloopcanbeforeach)
    *   [java-android/CallSuperFirst](https://pmd.github.io/pmd/pmd_rules_java_android.html#callsuperfirst)
    *   [java-android/CallSuperLast](https://pmd.github.io/pmd/pmd_rules_java_android.html#callsuperlast)
    *   [java-android/DoNotHardCodeSDCard](https://pmd.github.io/pmd/pmd_rules_java_android.html#donothardcodesdcard)
    *   [java-basic/OverrideBothEqualsAndHashcode](https://pmd.github.io/pmd/pmd_rules_java_basic.html#overridebothequalsandhashcode)
    *   [java-basic/ClassCastExceptionWithToArray](https://pmd.github.io/pmd/pmd_rules_java_basic.html#classcastexceptionwithtoarray)
    *   [java-basic/AvoidDecimalLiteralsInBigDecimalConstructor](https://pmd.github.io/pmd/pmd_rules_java_basic.html#avoiddecimalliteralsinbigdecimalconstructor)
    *   [java-basic/MisplacedNullCheck](https://pmd.github.io/pmd/pmd_rules_java_basic.html#misplacednullcheck)
    *   [java-basic/BrokenNullCheck](https://pmd.github.io/pmd/pmd_rules_java_basic.html#brokennullcheck)
    *   [java-basic/CheckResultSet](https://pmd.github.io/pmd/pmd_rules_java_basic.html#checkresultset)
    *   [java-basic/CheckSkipResult](https://pmd.github.io/pmd/pmd_rules_java_basic.html#checkskipresult)
    *   [java-clone/ProperCloneImplementation](https://pmd.github.io/pmd/pmd_rules_java_clone.html#propercloneimplementation)
    *   [java-clone/CloneThrowsCloneNotSupportedException](https://pmd.github.io/pmd/pmd_rules_java_clone.html#clonethrowsclonenotsupportedexception)
    *   [java-clone/CloneMethodMustImplementCloneable](https://pmd.github.io/pmd/pmd_rules_java_clone.html#clonemethodmustimplementcloneable)
    *   [java-clone/CloneMethodReturnTypeMustMatchClassName](https://pmd.github.io/pmd/pmd_rules_java_clone.html#clonemethodreturntypemustmatchclassname)
    *   [java-clone/CloneMethodMustBePublic](https://pmd.github.io/pmd/pmd_rules_java_clone.html#clonemethodmustbepublic)
    *   [java-controversial/DontImportSun](https://pmd.github.io/pmd/pmd_rules_java_controversial.html#dontimportsun)
    *   [java-controversial/SuspiciousOctalEscape](https://pmd.github.io/pmd/pmd_rules_java_controversial.html#suspiciousoctalescape)
    *   [java-controversial/CallSuperInConstructor](https://pmd.github.io/pmd/pmd_rules_java_controversial.html#callsuperinconstructor)
    *   [java-controversial/DataflowAnomalyAnalysis](https://pmd.github.io/pmd/pmd_rules_java_controversial.html#dataflowanomalyanalysis)
    *   [java-design/AccessorClassGeneration](https://pmd.github.io/pmd/pmd_rules_java_design.html#accessorclassgeneration)
    *   [java-design/AccessorMethodGeneration](https://pmd.github.io/pmd/pmd_rules_java_design.html#accessormethodgeneration)
    *   [java-design/CloseResource](https://pmd.github.io/pmd/pmd_rules_java_design.html#closeresource)
    *   [java-design/DefaultLabelNotLastInSwitchStmt](https://pmd.github.io/pmd/pmd_rules_java_design.html#defaultlabelnotlastinswitchstmt)
    *   [java-design/NonCaseLabelInSwitchStatement](https://pmd.github.io/pmd/pmd_rules_java_design.html#noncaselabelinswitchstatement)
    *   [java-design/BadComparison](https://pmd.github.io/pmd/pmd_rules_java_design.html#badcomparison)
    *   [java-design/EqualsNull](https://pmd.github.io/pmd/pmd_rules_java_design.html#equalsnull)
    *   [java-design/InstantiationToGetClass](https://pmd.github.io/pmd/pmd_rules_java_design.html#instantiationtogetclass)
    *   [java-design/IdempotentOperations](https://pmd.github.io/pmd/pmd_rules_java_design.html#idempotentoperations)
    *   [java-design/AvoidProtectedFieldInFinalClass](https://pmd.github.io/pmd/pmd_rules_java_design.html#avoidprotectedfieldinfinalclass)
    *   [java-design/AssignmentToNonFinalStatic](https://pmd.github.io/pmd/pmd_rules_java_design.html#assignmenttononfinalstatic)
    *   [java-design/MissingStaticMethodInNonInstantiatableClass](https://pmd.github.io/pmd/pmd_rules_java_design.html#missingstaticmethodinnoninstantiatableclass)
    *   [java-design/MissingBreakInSwitch](https://pmd.github.io/pmd/pmd_rules_java_design.html#missingbreakinswitch)
    *   [java-design/AvoidInstanceofChecksInCatchClause](https://pmd.github.io/pmd/pmd_rules_java_design.html#avoidinstanceofchecksincatchclause)
    *   [java-design/AbstractClassWithoutAbstractMethod](https://pmd.github.io/pmd/pmd_rules_java_design.html#abstractclasswithoutabstractmethod)
    *   [java-design/CompareObjectsWithEquals](https://pmd.github.io/pmd/pmd_rules_java_design.html#compareobjectswithequals)
    *   [java-design/SingleMethodSingleton](https://pmd.github.io/pmd/pmd_rules_java_design.html#singlemethodsingleton)
    *   [java-design/SingletonClassReturningNewInstance](https://pmd.github.io/pmd/pmd_rules_java_design.html#singletonclassreturningnewinstance)
    *   [java-design/PreserveStackTrace](https://pmd.github.io/pmd/pmd_rules_java_design.html#preservestacktrace)
    *   [java-design/AvoidProtectedMethodInFinalClassNotExtending](https://pmd.github.io/pmd/pmd_rules_java_design.html#avoidprotectedmethodinfinalclassnotextending)
    *   [java-design/ConstantsInInterface](https://pmd.github.io/pmd/pmd_rules_java_design.html#constantsininterface)
    *   [java-empty/EmptyCatchBlock](https://pmd.github.io/pmd/pmd_rules_java_empty.html#emptycatchblock)
    *   [java-empty/EmptyIfStmt](https://pmd.github.io/pmd/pmd_rules_java_empty.html#emptyifstmt)
    *   [java-empty/EmptyWhileStmt](https://pmd.github.io/pmd/pmd_rules_java_empty.html#emptywhilestmt)
    *   [java-empty/EmptyTryBlock](https://pmd.github.io/pmd/pmd_rules_java_empty.html#emptytryblock)
    *   [java-empty/EmptyFinallyBlock](https://pmd.github.io/pmd/pmd_rules_java_empty.html#emptyfinallyblock)
    *   [java-empty/EmptySwitchStatements](https://pmd.github.io/pmd/pmd_rules_java_empty.html#emptyswitchstatements)
    *   [java-empty/EmptySynchronizedBlock](https://pmd.github.io/pmd/pmd_rules_java_empty.html#emptysynchronizedblock)
    *   [java-empty/EmptyStatementNotInLoop](https://pmd.github.io/pmd/pmd_rules_java_empty.html#emptystatementnotinloop)
    *   [java-empty/EmptyInitializer](https://pmd.github.io/pmd/pmd_rules_java_empty.html#emptyinitializer)
    *   [java-empty/EmptyStatementBlock](https://pmd.github.io/pmd/pmd_rules_java_empty.html#emptystatementblock)
    *   [java-empty/EmptyStaticInitializer](https://pmd.github.io/pmd/pmd_rules_java_empty.html#emptystaticinitializer)
    *   [java-finalizers/EmptyFinalizer](https://pmd.github.io/pmd/pmd_rules_java_finalizers.html#emptyfinalizer)
    *   [java-finalizers/FinalizeOnlyCallsSuperFinalize](https://pmd.github.io/pmd/pmd_rules_java_finalizers.html#finalizeonlycallssuperfinalize)
    *   [java-finalizers/FinalizeOverloaded](https://pmd.github.io/pmd/pmd_rules_java_finalizers.html#finalizeoverloaded)
    *   [java-finalizers/FinalizeDoesNotCallSuperFinalize](https://pmd.github.io/pmd/pmd_rules_java_finalizers.html#finalizedoesnotcallsuperfinalize)
    *   [java-finalizers/FinalizeShouldBeProtected](https://pmd.github.io/pmd/pmd_rules_java_finalizers.html#finalizeshouldbeprotected)
    *   [java-finalizers/AvoidCallingFinalize](https://pmd.github.io/pmd/pmd_rules_java_finalizers.html#avoidcallingfinalize)
    *   [java-imports/DuplicateImports](https://pmd.github.io/pmd/pmd_rules_java_imports.html#duplicateimports)
    *   [java-imports/DontImportJavaLang](https://pmd.github.io/pmd/pmd_rules_java_imports.html#dontimportjavalang)
    *   [java-imports/UnusedImports](https://pmd.github.io/pmd/pmd_rules_java_imports.html#unusedimports)
    *   [java-imports/ImportFromSamePackage](https://pmd.github.io/pmd/pmd_rules_java_imports.html#importfromsamepackage)
    *   [java-imports/UnnecessaryFullyQualifiedName](https://pmd.github.io/pmd/pmd_rules_java_imports.html#unnecessaryfullyqualifiedname)
    *   [java-j2ee/UseProperClassLoader](https://pmd.github.io/pmd/pmd_rules_java_j2ee.html#useproperclassloader)
    *   [java-j2ee/DoNotCallSystemExit](https://pmd.github.io/pmd/pmd_rules_java_j2ee.html#donotcallsystemexit)
    *   [java-j2ee/StaticEJBFieldShouldBeFinal](https://pmd.github.io/pmd/pmd_rules_java_j2ee.html#staticejbfieldshouldbefinal)
    *   [java-javabeans/BeanMembersShouldSerialize](https://pmd.github.io/pmd/pmd_rules_java_javabeans.html#beanmembersshouldserialize)
    *   [java-javabeans/MissingSerialVersionUID](https://pmd.github.io/pmd/pmd_rules_java_javabeans.html#missingserialversionuid)
    *   [java-junit/JUnitStaticSuite](https://pmd.github.io/pmd/pmd_rules_java_junit.html#junitstaticsuite)
    *   [java-junit/JUnitSpelling](https://pmd.github.io/pmd/pmd_rules_java_junit.html#junitspelling)
    *   [java-junit/TestClassWithoutTestCases](https://pmd.github.io/pmd/pmd_rules_java_junit.html#testclasswithouttestcases)
    *   [java-junit/UnnecessaryBooleanAssertion](https://pmd.github.io/pmd/pmd_rules_java_junit.html#unnecessarybooleanassertion)
    *   [java-junit/UseAssertEqualsInsteadOfAssertTrue](https://pmd.github.io/pmd/pmd_rules_java_junit.html#useassertequalsinsteadofasserttrue)
    *   [java-junit/UseAssertSameInsteadOfAssertTrue](https://pmd.github.io/pmd/pmd_rules_java_junit.html#useassertsameinsteadofasserttrue)
    *   [java-junit/UseAssertNullInsteadOfAssertTrue](https://pmd.github.io/pmd/pmd_rules_java_junit.html#useassertnullinsteadofasserttrue)
    *   [java-junit/UseAssertTrueInsteadOfAssertEquals](https://pmd.github.io/pmd/pmd_rules_java_junit.html#useasserttrueinsteadofassertequals)
    *   [java-logging-jakarta-commons/UseCorrectExceptionLogging](https://pmd.github.io/pmd/pmd_rules_java_logging-jakarta-commons.html#usecorrectexceptionlogging)
    *   [java-logging-jakarta-commons/ProperLogger](https://pmd.github.io/pmd/pmd_rules_java_logging-jakarta-commons.html#properlogger)
    *   [java-logging/MoreThanOneLogger](https://pmd.github.io/pmd/pmd_rules_java_logging.html#morethanonelogger)
    *   [java-logging/LoggerIsNotStaticFinal](https://pmd.github.io/pmd/pmd_rules_java_logging.html#loggerisnotstaticfinal)
    *   [java-logging/InvalidSlf4jMessageFormat](https://pmd.github.io/pmd/pmd_rules_java_logging.html#invalidslf4jmessageformat)
    *   [java-naming/MethodWithSameNameAsEnclosingClass](https://pmd.github.io/pmd/pmd_rules_java_naming.html#methodwithsamenameasenclosingclass)
    *   [java-naming/SuspiciousHashcodeMethodName](https://pmd.github.io/pmd/pmd_rules_java_naming.html#suspicioushashcodemethodname)
    *   [java-naming/SuspiciousConstantFieldName](https://pmd.github.io/pmd/pmd_rules_java_naming.html#suspiciousconstantfieldname)
    *   [java-naming/SuspiciousEqualsMethodName](https://pmd.github.io/pmd/pmd_rules_java_naming.html#suspiciousequalsmethodname)
    *   [java-naming/BooleanGetMethodName](https://pmd.github.io/pmd/pmd_rules_java_naming.html#booleangetmethodname)
    *   [java-strictexception/AvoidCatchingThrowable](https://pmd.github.io/pmd/pmd_rules_java_strictexception.html#avoidcatchingthrowable)
    *   [java-strictexception/AvoidCatchingNPE](https://pmd.github.io/pmd/pmd_rules_java_strictexception.html#avoidcatchingnpe)
    *   [java-strictexception/DoNotExtendJavaLangError](https://pmd.github.io/pmd/pmd_rules_java_strictexception.html#donotextendjavalangerror)
    *   [java-strictexception/DoNotThrowExceptionInFinally](https://pmd.github.io/pmd/pmd_rules_java_strictexception.html#donotthrowexceptioninfinally)
    *   [java-strictexception/AvoidLosingExceptionInformation](https://pmd.github.io/pmd/pmd_rules_java_strictexception.html#avoidlosingexceptioninformation)
    *   [java-strings/UnnecessaryCaseChange](https://pmd.github.io/pmd/pmd_rules_java_strings.html#unnecessarycasechange)
    *   [java-strings/StringBufferInstantiationWithChar](https://pmd.github.io/pmd/pmd_rules_java_strings.html#stringbufferinstantiationwithchar)
    *   [java-strings/UseEqualsToCompareStrings](https://pmd.github.io/pmd/pmd_rules_java_strings.html#usequalstocomparestrings)
    *   [java-unnecessary/UnnecessaryConversionTemporary](https://pmd.github.io/pmd/pmd_rules_java_unnecessary.html#unnecessaryconversiontemporary)
    *   [java-unnecessary/UnnecessaryReturn](https://pmd.github.io/pmd/pmd_rules_java_unnecessary.html#unnecessaryreturn)
    *   [java-unnecessary/UselessOperationOnImmutable](https://pmd.github.io/pmd/pmd_rules_java_unnecessary.html#uselessoperationonimmutable)
    *   [java-unnecessary/UnusedNullCheckInEquals](https://pmd.github.io/pmd/pmd_rules_java_unnecessary.html#unusednullcheckinequals)
    *   [java-unusedcode/UnusedPrivateField](https://pmd.github.io/pmd/pmd_rules_java_unusedcode.html#unusedprivatefield)
    *   [java-unusedcode/UnusedLocalVariable](https://pmd.github.io/pmd/pmd_rules_java_unusedcode.html#unusedlocalvariable)
    *   [java-unusedcode/UnusedPrivateMethod](https://pmd.github.io/pmd/pmd_rules_java_unusedcode.html#unusedprivatemethod)
    *   [java-unusedcode/UnusedFormalParameter](https://pmd.github.io/pmd/pmd_rules_java_unusedcode.html#unusedformalparameter)
    *   [java-migrating/AvoidEnumAsIdentifier](https://pmd.github.io/pmd/pmd_rules_java_migrating.html#avoidenumasidentifier)
    *   [java-migrating/AvoidAssertAsIdentifier](https://pmd.github.io/pmd/pmd_rules_java_migrating.html#avoidassertasidentifier)
    *   [java-design/SimpleDateFormatNeedsLocale](https://pmd.github.io/pmd/pmd_rules_java_design.html#simpledateformatneedslocale)
    *   [java-design/UseLocaleWithCaseConversions](https://pmd.github.io/pmd/pmd_rules_java_design.html#uselocalewithcaseconversions)
    *   [java-naming/AvoidFieldNameMatchingTypeName](https://pmd.github.io/pmd/pmd_rules_java_naming.html#avoidfieldnamematchingtypename)
    *   [java-naming/AvoidFieldNameMatchingMethodName](https://pmd.github.io/pmd/pmd_rules_java_naming.html#avoidfieldnamematchingmethodname)
    *   [java-basic/ReturnFromFinallyBlock](https://pmd.github.io/pmd/pmd_rules_java_basic.html#returnfromfinallyblock)

*   Code Style / Naming = `codestyle.xml`:
    *   [java-controversial/UnnecessaryConstructor](https://pmd.github.io/pmd/pmd_rules_java_controversial.html#unnecessaryconstructor)
    *   [java-controversial/OnlyOneReturn](https://pmd.github.io/pmd/pmd_rules_java_controversial.html#onlyonereturn)
    *   [java-controversial/AtLeastOneConstructor](https://pmd.github.io/pmd/pmd_rules_java_controversial.html#atleastoneconstructor)
    *   [java-controversial/UnnecessaryParentheses](https://pmd.github.io/pmd/pmd_rules_java_controversial.html#unnecessaryparentheses)
    *   [java-controversial/DefaultPackage](https://pmd.github.io/pmd/pmd_rules_java_controversial.html#defaultpackage)
    *   [java-controversial/AvoidFinalLocalVariable](https://pmd.github.io/pmd/pmd_rules_java_controversial.html#avoidfinallocalvariable)
    *   [java-controversial/AvoidUsingNativeCode](https://pmd.github.io/pmd/pmd_rules_java_controversial.html#avoidusingnativecode)
    *   [java-controversial/AvoidPrefixingMethodParameters](https://pmd.github.io/pmd/pmd_rules_java_controversial.html#avoidprefixingmethodparameters)
    *   [java-design/UnnecessaryLocalBeforeReturn](https://pmd.github.io/pmd/pmd_rules_java_design.html#unnecessarylocalbeforereturn)
    *   [java-design/EmptyMethodInAbstractClassShouldBeAbstract](https://pmd.github.io/pmd/pmd_rules_java_design.html#emptymethodinabstractclassshouldbeabstract)
    *   [java-design/FieldDeclarationsShouldBeAtStartOfClass](https://pmd.github.io/pmd/pmd_rules_java_design.html#fielddeclarationsshouldbeatstartofclass)
    *   [java-imports/TooManyStaticImports](https://pmd.github.io/pmd/pmd_rules_java_imports.html#toomanystaticimports)
    *   [java-j2ee/MDBAndSessionBeanNamingConvention](https://pmd.github.io/pmd/pmd_rules_java_j2ee.html#mdbandsessionbeannamingconvention)
    *   [java-j2ee/RemoteSessionInterfaceNamingConvention](https://pmd.github.io/pmd/pmd_rules_java_j2ee.html#remotesessioninterfacenamingconvention)
    *   [java-j2ee/LocalInterfaceSessionNamingConvention](https://pmd.github.io/pmd/pmd_rules_java_j2ee.html#localinterfacesessionnamingconvention)
    *   [java-j2ee/LocalHomeNamingConvention](https://pmd.github.io/pmd/pmd_rules_java_j2ee.html#localhomenamingconvention)
    *   [java-j2ee/RemoteInterfaceNamingConvention](https://pmd.github.io/pmd/pmd_rules_java_j2ee.html#remoteinterfacenamingconvention)
    *   [java-naming/ShortVariable](https://pmd.github.io/pmd/pmd_rules_java_naming.html#shortvariable)
    *   [java-naming/LongVariable](https://pmd.github.io/pmd/pmd_rules_java_naming.html#longvariable)
    *   [java-naming/ShortMethodName](https://pmd.github.io/pmd/pmd_rules_java_naming.html#shortmethodname)
    *   [java-naming/VariableNamingConventions](https://pmd.github.io/pmd/pmd_rules_java_naming.html#variablenamingconventions)
    *   [java-naming/MethodNamingConventions](https://pmd.github.io/pmd/pmd_rules_java_naming.html#methodnamingconventions)
    *   [java-naming/ClassNamingConventions](https://pmd.github.io/pmd/pmd_rules_java_naming.html#classnamingconventions)
    *   [java-naming/AbstractNaming](https://pmd.github.io/pmd/pmd_rules_java_naming.html#abstractnaming)
    *   [java-naming/AvoidDollarSigns](https://pmd.github.io/pmd/pmd_rules_java_naming.html#avoiddollarsigns)
    *   [java-naming/NoPackage](https://pmd.github.io/pmd/pmd_rules_java_naming.html#nopackage)
    *   [java-naming/PackageCase](https://pmd.github.io/pmd/pmd_rules_java_naming.html#packagecase)
    *   [java-naming/MisleadingVariableName](https://pmd.github.io/pmd/pmd_rules_java_naming.html#misleadingvariablename)
    *   [java-naming/ShortClassName](https://pmd.github.io/pmd/pmd_rules_java_naming.html#shortclassname)
    *   [java-naming/GenericsNaming](https://pmd.github.io/pmd/pmd_rules_java_naming.html#genericsnaming)
    *   [java-optimizations/PrematureDeclaration](https://pmd.github.io/pmd/pmd_rules_java_optimizations.html#prematuredeclaration)
    *   [java-unnecessary/UnnecessaryFinalModifier](https://pmd.github.io/pmd/pmd_rules_java_unnecessary.html#unnecessaryfinalmodifier)
    *   [java-unnecessary/UselessParentheses](https://pmd.github.io/pmd/pmd_rules_java_unnecessary.html#uselessparentheses)
    *   [java-unnecessary/UselessQualifiedThis](https://pmd.github.io/pmd/pmd_rules_java_unnecessary.html#uselessqualifiedthis)
    *   [java-unnecessary/UnnecessaryModifier](https://pmd.github.io/pmd/pmd_rules_java_unnecessary.html#unnecessarymodifier)
    *   [java-braces/IfStmtsMustUseBraces](https://pmd.github.io/pmd/pmd_rules_java_braces.html#ifstmtsmustusebraces)
    *   [java-braces/WhileLoopsMustUseBraces](https://pmd.github.io/pmd/pmd_rules_java_braces.html#whileloopsmustusebraces)
    *   [java-braces/IfElseStmtsMustUseBraces](https://pmd.github.io/pmd/pmd_rules_java_braces.html#ifelsestmtsmustusebraces)
    *   [java-braces/ForLoopsMustUseBraces](https://pmd.github.io/pmd/pmd_rules_java_braces.html#forloopsmustusebraces)
    *   [java-comments/CommentDefaultAccessModifier](https://pmd.github.io/pmd/pmd_rules_java_comments.html#commentdefaultaccessmodifier)

*   Multithreaded Correctness = `multithreading.xml`:
    *   [java-basic/DoubleCheckedLocking](https://pmd.github.io/pmd/pmd_rules_java_basic.html#doublecheckedlocking)
    *   [java-basic/AvoidThreadGroup](https://pmd.github.io/pmd/pmd_rules_java_basic.html#avoidthreadgroup)
    *   [java-basic/DontCallThreadRun](https://pmd.github.io/pmd/pmd_rules_java_basic.html#dontcallthreadrun)
    *   [java-controversial/AvoidUsingVolatile](https://pmd.github.io/pmd/pmd_rules_java_controversial.html#avoidusingvolatile)
    *   [java-controversial/UseConcurrentHashMap](https://pmd.github.io/pmd/pmd_rules_java_controversial.html#useconcurrenthashmap)
    *   [java-design/AvoidSynchronizedAtMethodLevel](https://pmd.github.io/pmd/pmd_rules_java_design.html#avoidsynchronizedatmethodlevel)
    *   [java-design/UseNotifyAllInsteadOfNotify](https://pmd.github.io/pmd/pmd_rules_java_design.html#usenotifyallinsteadofnotify)
    *   [java-design/NonThreadSafeSingleton](https://pmd.github.io/pmd/pmd_rules_java_design.html#nonthreadsafesingleton)
    *   [java-design/UnsynchronizedStaticDateFormatter](https://pmd.github.io/pmd/pmd_rules_java_design.html#unsynchronizedstaticdateformatter)
    *   [java-j2ee/DoNotUseThreads](https://pmd.github.io/pmd/pmd_rules_java_j2ee.html#donotusethreads)

*   Bad Practice / Best Practice = `bestpractices.xml`:
    *   [java-basic/AvoidUsingHardCodedIP](https://pmd.github.io/pmd/pmd_rules_java_basic.html#avoidusinghardcodedip)
    *   [java-controversial/NullAssignment](https://pmd.github.io/pmd/pmd_rules_java_controversial.html#nullassignment)
    *   [java-coupling/LooseCoupling](https://pmd.github.io/pmd/pmd_rules_java_coupling.html#loosecoupling)
    *   [java-design/SwitchStmtsShouldHaveDefault](https://pmd.github.io/pmd/pmd_rules_java_design.html#switchstmtsshouldhavedefault)
    *   [java-design/AvoidReassigningParameters](https://pmd.github.io/pmd/pmd_rules_java_design.html#avoidreassigningparameters)
    *   [java-design/PositionLiteralsFirstInComparisons](https://pmd.github.io/pmd/pmd_rules_java_design.html#positionliteralsfirstincomparisons)
    *   [java-design/PositionLiteralsFirstInCaseInsensitiveComparisons](https://pmd.github.io/pmd/pmd_rules_java_design.html#positionliteralsfirstincaseinsensitivecomparisons)
    *   [java-design/UseVarargs](https://pmd.github.io/pmd/pmd_rules_java_design.html#usevarargs)
    *   [java-junit/JUnitAssertionsShouldIncludeMessage](https://pmd.github.io/pmd/pmd_rules_java_junit.html#junitassertionsshouldincludemessage)
    *   [java-junit/JUnitTestsShouldIncludeAssert](https://pmd.github.io/pmd/pmd_rules_java_junit.html#junittestshouldincludeassert)
    *   [java-junit/JUnitTestContainsTooManyAsserts](https://pmd.github.io/pmd/pmd_rules_java_junit.html#junittestcontainstoomanyassertions)
    *   [java-logging-jakarta-commons/GuardDebugLogging](https://pmd.github.io/pmd/pmd_rules_java_logging-jakarta-commons.html#guarddebuglogging)
    *   [java-logging-jakarta-commons/GuardLogStatement](https://pmd.github.io/pmd/pmd_rules_java_logging-jakarta-commons.html#guardlogstatement)
    *   [java-logging/SystemPrintln](https://pmd.github.io/pmd/pmd_rules_java_logging.html#systemprintln)
    *   [java-logging/AvoidPrintStackTrace](https://pmd.github.io/pmd/pmd_rules_java_logging.html#avoidprintstacktrace)
    *   [java-logging/GuardLogStatementJavaUtil](https://pmd.github.io/pmd/pmd_rules_java_logging.html#guardlogstatementjavautil)
    *   [java-strings/AvoidStringBufferField](https://pmd.github.io/pmd/pmd_rules_java_strings.html#avoidstringbufferfield)
    *   [java-sunsecure/MethodReturnsInternalArray](https://pmd.github.io/pmd/pmd_rules_java_sunsecure.html#methodreturnsinternalarray)
    *   [java-sunsecure/ArrayIsStoredDirectly](https://pmd.github.io/pmd/pmd_rules_java_sunsecure.html#arrayisstoreddirectly)
    *   [java-migrating/ReplaceVectorWithList](https://pmd.github.io/pmd/pmd_rules_java_migrating.html#replacevectorwithlist)
    *   [java-migrating/ReplaceHashtableWithMap](https://pmd.github.io/pmd/pmd_rules_java_migrating.html#replacehashtablewithmap)
    *   [java-migrating/ReplaceEnumerationWithIterator](https://pmd.github.io/pmd/pmd_rules_java_migrating.html#replaceenumerationwithiterator)
    *   [java-migrating/JUnit4TestShouldUseBeforeAnnotation](https://pmd.github.io/pmd/pmd_rules_java_migrating.html#junit4testshouldusebeforeannotation)
    *   [java-migrating/JUnit4TestShouldUseAfterAnnotation](https://pmd.github.io/pmd/pmd_rules_java_migrating.html#junit4testshoulduseafterannotation)
    *   [java-migrating/JUnit4TestShouldUseTestAnnotation](https://pmd.github.io/pmd/pmd_rules_java_migrating.html#junit4testshouldusetestannotation)
    *   [java-migrating/JUnit4SuitesShouldUseSuiteAnnotation](https://pmd.github.io/pmd/pmd_rules_java_migrating.html#junit4suitesshouldusesuiteannotation)
    *   [java-migrating/JUnitUseExpected](https://pmd.github.io/pmd/pmd_rules_java_migrating.html#junituseexpected)

*   Performance / Optimization = `performance.xml`:
    *   [java-basic/BooleanInstantiation](https://pmd.github.io/pmd/pmd_rules_java_basic.html#booleaninstantiation)
    *   [java-basic/BigIntegerInstantiation](https://pmd.github.io/pmd/pmd_rules_java_basic.html#bigintegerinstantiation)
    *   [java-basic/AvoidUsingShortType](https://pmd.github.io/pmd/pmd_rules_java_basic.html#avoidusingshorttype)
    *   [java-controversial/DoNotCallGarbageCollectionExplicitly](https://pmd.github.io/pmd/pmd_rules_java_controversial.html#donotcallgarbagecollectionexplicitely)
    *   [java-design/OptimizableToArrayCall](https://pmd.github.io/pmd/pmd_rules_java_design.html#optimizabletoarraycall)
    *   [java-optimizations/LocalVariableCouldBeFinal](https://pmd.github.io/pmd/pmd_rules_java_optimizations.html#localvariablecouldbefinal)
    *   [java-optimizations/MethodArgumentCouldBeFinal](https://pmd.github.io/pmd/pmd_rules_java_optimizations.html#methodargumentcouldbefinal)
    *   [java-optimizations/AvoidInstantiatingObjectsInLoops](https://pmd.github.io/pmd/pmd_rules_java_optimizations.html#avoidinstantiatingobjectsinloops)
    *   [java-optimizations/UseArrayListInsteadOfVector](https://pmd.github.io/pmd/pmd_rules_java_optimizations.html#usearraylistinsteadofvector)
    *   [java-optimizations/SimplifyStartsWith](https://pmd.github.io/pmd/pmd_rules_java_optimizations.html#simplifystartswith)
    *   [java-optimizations/UseStringBufferForStringAppends](https://pmd.github.io/pmd/pmd_rules_java_optimizations.html#usestringbufferforstringappends)
    *   [java-optimizations/UseArraysAsList](https://pmd.github.io/pmd/pmd_rules_java_optimizations.html#usearraysaslist)
    *   [java-optimizations/AvoidArrayLoops](https://pmd.github.io/pmd/pmd_rules_java_optimizations.html#avoidarrayloops)
    *   [java-optimizations/UnnecessaryWrapperObjectCreation](https://pmd.github.io/pmd/pmd_rules_java_optimizations.html#unnecessarywrapperobjectcreation)
    *   [java-optimizations/AddEmptyString](https://pmd.github.io/pmd/pmd_rules_java_optimizations.html#addemptystring)
    *   [java-optimizations/RedundantFieldInitializer](https://pmd.github.io/pmd/pmd_rules_java_optimizations.html#redundantfieldinitializer)
    *   [java-strings/StringInstantiation](https://pmd.github.io/pmd/pmd_rules_java_strings.html#stringinstantiation)
    *   [java-strings/StringToString](https://pmd.github.io/pmd/pmd_rules_java_strings.html#stringtostring)
    *   [java-strings/InefficientStringBuffering](https://pmd.github.io/pmd/pmd_rules_java_strings.html#inefficientstringbuffering)
    *   [java-strings/UseStringBufferLength](https://pmd.github.io/pmd/pmd_rules_java_strings.html#usestringbufferlength)
    *   [java-strings/AppendCharacterWithChar](https://pmd.github.io/pmd/pmd_rules_java_strings.html#appendcharacterwithchar)
    *   [java-strings/ConsecutiveAppendsShouldReuse](https://pmd.github.io/pmd/pmd_rules_java_strings.html#consecutiveappendsshouldreuse)
    *   [java-strings/ConsecutiveLiteralAppends](https://pmd.github.io/pmd/pmd_rules_java_strings.html#consecutiveliteralappends)
    *   [java-strings/UseIndexOfChar](https://pmd.github.io/pmd/pmd_rules_java_strings.html#useindexofchar)
    *   [java-strings/InefficientEmptyStringCheck](https://pmd.github.io/pmd/pmd_rules_java_strings.html#inefficientemptystringcheck)
    *   [java-strings/InsufficientStringBufferDeclaration](https://pmd.github.io/pmd/pmd_rules_java_strings.html#insufficientstringbufferdeclaration)
    *   [java-strings/UselessStringValueOf](https://pmd.github.io/pmd/pmd_rules_java_strings.html#uselessstringvalueof)
    *   [java-migrating/IntegerInstantiation](https://pmd.github.io/pmd/pmd_rules_java_migrating.html#integerinstantiation)
    *   [java-migrating/ByteInstantiation](https://pmd.github.io/pmd/pmd_rules_java_migrating.html#byteinstantiation)
    *   [java-migrating/ShortInstantiation](https://pmd.github.io/pmd/pmd_rules_java_migrating.html#shortinstantiation)
    *   [java-migrating/LongInstantiation](https://pmd.github.io/pmd/pmd_rules_java_migrating.html#longinstantiation)

*   Comments / Documentation = `documentation.xml`:
    *   [java-comments/CommentRequired](https://pmd.github.io/pmd/pmd_rules_java_comments.html#commentrequired)
    *   [java-comments/CommentSize](https://pmd.github.io/pmd/pmd_rules_java_comments.html#commentsize)
    *   [java-comments/CommentContent](https://pmd.github.io/pmd/pmd_rules_java_comments.html#commentcontent)
    *   [java-design/UncommentedEmptyMethodBody](https://pmd.github.io/pmd/pmd_rules_java_design.html#uncommentedemptymethodbody)
    *   [java-design/UncommentedEmptyConstructor](https://pmd.github.io/pmd/pmd_rules_java_design.html#uncommentedemptyconstructor)

*   Design / API / Complexity / Code Size = `design.xml`:
    *   [java-coupling/CouplingBetweenObjects](https://pmd.github.io/pmd/pmd_rules_java_coupling.html#couplingbetweenobjects)
    *   [java-coupling/ExcessiveImports](https://pmd.github.io/pmd/pmd_rules_java_coupling.html#excessiveimports)
    *   [java-coupling/LoosePackageCoupling](https://pmd.github.io/pmd/pmd_rules_java_coupling.html#loosepackagecoupling)
    *   [java-coupling/LawOfDemeter](https://pmd.github.io/pmd/pmd_rules_java_coupling.html#lawofdemeter)
    *   [java-design/UseUtilityClass](https://pmd.github.io/pmd/pmd_rules_java_design.html#useutilityclass)
    *   [java-design/FinalFieldCouldBeStatic](https://pmd.github.io/pmd/pmd_rules_java_design.html#finalfieldcouldbestatic)
    *   [java-design/ImmutableField](https://pmd.github.io/pmd/pmd_rules_java_design.html#immutablefield)
    *   [java-design/ClassWithOnlyPrivateConstructorsShouldBeFinal](https://pmd.github.io/pmd/pmd_rules_java_design.html#classwithonlyprivateconstructorsshouldbefinal)
    *   [java-design/SingularField](https://pmd.github.io/pmd/pmd_rules_java_design.html#singularfield)
    *   [java-design/AbstractClassWithoutAnyMethod](https://pmd.github.io/pmd/pmd_rules_java_design.html#abstractclasswithoutanymethod)
    *   [java-design/GodClass](https://pmd.github.io/pmd/pmd_rules_java_design.html#godclass)
    *   [java-strictexception/SignatureDeclareThrowsException](https://pmd.github.io/pmd/pmd_rules_java_strictexception.html#signaturedeclarethrowsexception)
    *   [java-strictexception/ExceptionAsFlowControl](https://pmd.github.io/pmd/pmd_rules_java_strictexception.html#exceptionasflowcontrol)
    *   [java-strictexception/AvoidThrowingRawExceptionTypes](https://pmd.github.io/pmd/pmd_rules_java_strictexception.html#avoidthrowingrawexceptiontypes)
    *   [java-strictexception/AvoidThrowingNullPointerException](https://pmd.github.io/pmd/pmd_rules_java_strictexception.html#avoidthrowingnullpointerexception)
    *   [java-strictexception/AvoidCatchingGenericException](https://pmd.github.io/pmd/pmd_rules_java_strictexception.html#avoidcatchinggenericexception)
    *   [java-unnecessary/UselessOverridingMethod](https://pmd.github.io/pmd/pmd_rules_java_unnecessary.html#uselessoverridingmethod)
    *   [java-controversial/UseObjectForClearerAPI](https://pmd.github.io/pmd/pmd_rules_java_controversial.html#useobjectforclearerapi)
    *   [java-basic/CollapsibleIfStatements](https://pmd.github.io/pmd/pmd_rules_java_basic.html#collapsibleifstatements)
    *   [java-basic/SimplifiedTernary](https://pmd.github.io/pmd/pmd_rules_java_basic.html#simplifiedternary)
    *   [java-codesize/NPathComplexity](https://pmd.github.io/pmd/pmd_rules_java_codesize.html#npathcomplexity)
    *   [java-codesize/ExcessiveMethodLength](https://pmd.github.io/pmd/pmd_rules_java_codesize.html#excessivemethodlength)
    *   [java-codesize/ExcessiveParameterList](https://pmd.github.io/pmd/pmd_rules_java_codesize.html#excessiveparameterlist)
    *   [java-codesize/ExcessiveClassLength](https://pmd.github.io/pmd/pmd_rules_java_codesize.html#excessiveclasslength)
    *   [java-codesize/CyclomaticComplexity](https://pmd.github.io/pmd/pmd_rules_java_codesize.html#cyclomaticcomplexity)
    *   [java-codesize/StdCyclomaticComplexity](https://pmd.github.io/pmd/pmd_rules_java_codesize.html#stdcyclomaticcomplexity)
    *   [java-codesize/ModifiedCyclomaticComplexity](https://pmd.github.io/pmd/pmd_rules_java_codesize.html#modifiedcyclomaticcomplexity)
    *   [java-codesize/ExcessivePublicCount](https://pmd.github.io/pmd/pmd_rules_java_codesize.html#excessivepubliccount)
    *   [java-codesize/TooManyFields](https://pmd.github.io/pmd/pmd_rules_java_codesize.html#toomanyfields)
    *   [java-codesize/NcssMethodCount](https://pmd.github.io/pmd/pmd_rules_java_codesize.html#ncssmethodcount)
    *   [java-codesize/NcssTypeCount](https://pmd.github.io/pmd/pmd_rules_java_codesize.html#ncsstypecount)
    *   [java-codesize/NcssConstructorCount](https://pmd.github.io/pmd/pmd_rules_java_codesize.html#ncssconstructorcount)
    *   [java-codesize/NcssCount](https://pmd.github.io/pmd/pmd_rules_java_codesize.html#ncsscount)
    *   [java-codesize/TooManyMethods](https://pmd.github.io/pmd/pmd_rules_java_codesize.html#toomanymethods)
    *   [java-design/SimplifyBooleanReturns](https://pmd.github.io/pmd/pmd_rules_java_design.html#simplifybooleanreturns)
    *   [java-design/SimplifyBooleanExpressions](https://pmd.github.io/pmd/pmd_rules_java_design.html#simplifybooleanexpressions)
    *   [java-design/AvoidDeeplyNestedIfStmts](https://pmd.github.io/pmd/pmd_rules_java_design.html#avoiddeeplynestedifstmts)
    *   [java-design/SwitchDensity](https://pmd.github.io/pmd/pmd_rules_java_design.html#switchdensity)
    *   [java-design/SimplifyConditional](https://pmd.github.io/pmd/pmd_rules_java_design.html#simplifyconditional)
    *   [java-design/TooFewBranchesForASwitchStatement](https://pmd.github.io/pmd/pmd_rules_java_design.html#toofewbranchesforaswitchstatement)
    *   [java-design/LogicInversion](https://pmd.github.io/pmd/pmd_rules_java_design.html#logicinversion)
    *   [java-junit/SimplifyBooleanAssertion](https://pmd.github.io/pmd/pmd_rules_java_junit.html#simplifybooleanassertion)
    *   [java-strictexception/AvoidRethrowingException](https://pmd.github.io/pmd/pmd_rules_java_strictexception.html#avoidrethrowingexception)
    *   [java-strictexception/AvoidThrowingNewInstanceOfSameException](https://pmd.github.io/pmd/pmd_rules_java_strictexception.html#avoidthrowingnewinstanceofsameexception)


*   Security = `security.xml`:
    *   Currently, we have no rules for Java in this category

**Current rulesets**

*   Android
*   Basic
*   Braces
*   Clone
*   Codesize
*   Comments
*   Controversial
*   Coupling
*   Design
*   Empty
*   Finalizers
*   Imports
*   J2EE
*   JavaBeans
*   JUnit
*   Logging Jakarta Commons
*   Logging Java
*   Migrating
*   Naming
*   Optimizations
*   Strict Exceptions
*   Strings
*   Sun Secure
*   Unnecessary
*   Unused Code


### Other tools

**[SpotBugs](http://spotbugs.readthedocs.io/en/latest/bugDescriptions.html) / [Findbugs](http://findbugs.sourceforge.net/bugDescriptions.html)**

*   Bad practice
*   Bogus random noise
*   Correctness
*   Dodgy Code (Style)
*   Experimental
*   Internationalization
*   Malicious code vulnerability
*   Multithreaded correctness
*   Performance
*   Security

**[CheckStyle](http://checkstyle.sourceforge.net/checks.html)**

*   Annotation
*   Blocks
*   Coding
*   Design
*   Header
*   Imports
*   Javadoc
*   Metrics
*   Misc
*   Modifier
*   Naming
*   Regexp
*   Sizes
*   Whitespace

**[SonarJava](https://www.sonarsource.com/products/codeanalyzers/sonarjava.html)**

Types

*   Bugs
*   Finding?
*   Code Smells
*   Vulnerabilities

Tags

*   CWE
*   SANS Top 25
*   OWASP
*   MISRA
*   CERT

See also [Rules Repository](https://jira.sonarsource.com/browse/RSPEC/)

**[CodeClimate](https://github.com/codeclimate/spec/blob/master/SPEC.md#categories)**

*   Bug Risk
*   Clarity
*   Compatibility
*   Complexity
*   Duplication
*   Performance
*   Security
*   Style

**[Codacy](https://support.codacy.com/hc/en-us/articles/207280469-What-do-the-different-issues-categories-mean-)**

*   Error Prone
*   Code Style
*   Unused Code
*   Security
*   Compatibility
*   Performance
*   Documentation

**[Codenarc](http://codenarc.sourceforge.net/codenarc-rule-index.html)**

*   Basic
*   Braces
*   Concurrency
*   Convention
*   Design
*   DRY
*   Enhanced
*   Exceptions
*   Formatting
*   Generic
*   Grails
*   Groovyism
*   Imports
*   JDBC
*   JUnit
*   Logging
*   Naming
*   Size/Complexity
*   Security
*   Serialization
*   Unnecessary
*   Unused

### Mapping to other tools

TODO

## Using the rules in custom rulesets

1.  Old way is still working:

        <rule ref="java-basic/JumbledIncrementer" />
        <rule ref="rulesets/java/basic.html/JumbledIncrementer" />

2.  New way, just by using the rule name:

        <rule ref="java/JumbledIncrementer" />

    Note: This means, that rule names **must be unique within a language**.

    Note: This will be the preferred way of referencing rules in custom rulesets as it has the advantage, that we could move rules between categories later, without destroying custom rulesets (see 3).

    Alternative:

        <rule ref="pmd-java:JumbledIncrementer" />

    Note: This would introduce a namespace "pmd".

3.  New way, using the primary category:

        <rule ref="java-correctness/JumbledIncrementer" />

    What to do, when we decide to move the rule into another category? We could still find the rule just by name (as in 2) and print a warning, that the
    rule has been moved.

    Note: not sure, whether we should promote this usage. It would just work right now without any code change, since the pattern resolves to "rulesets/java/correctness.xml/JumbledIncrementer".

4.  Referencing a complete ruleset:

        <rule ref="java-basic" /> <!-- old way 1 - still working -->
        <rule ref="rulesets/java/basic.html" /> <!-- old way 2 - still working -->

        <rule ref="java-correctness" /> <!-- new category ruleset "correctness", way 1 -->
        <rule ref="rulesets/java/correctness.html" /> <!-- new category ruleset "correctness", way 2 -->

5.  Mixing built-in rulesets and custom rulesets.
    Assume, we have a custom ruleset available in the classpath as `/com/example/pmd/rules.xml` which defines a rule `PackageMustStartWithComExample`.

        <rule ref="com/example/pmd/rules.xml/PackageMustStartWithComExample" />
        <rule ref="java/JumbledIncrementer" />

## Rulesets for specific use cases

We might provide rulesets for specific use cases, such as a "Starter Ruleset", "JUnit", "Android", "Internationalization (i18n)", "**All**" ... .
For that, we might use "tagging rulesets": rulesets, that just reference rules and are stored in the subdirectory "tags":

    <rule ref="rulesets/java/tags/starter.xml" />
    <rule ref="rulesets/java/tags/android.xml" />
    <rule ref="rulesets/java/tags/junit.xml" />

That way, we avoid name clashes with the old, deprecated rulesets.

Combining multiple tags into a custom ruleset might include the same rule more than once: This must be no problem and
should not affect the usage of tags in any way.

## Constraints / Conventions for rules and rulesets

**Rules**

*   All rules within one language must have a **unique rule name**
*   Each rule is defined in exactly one primary category ruleset.

**Primary Category Rulesets**

*   stored in classpath like now under `/rulesets/java/<categoryname>.xml`
*   It must contain only rules of **one language**
*   It only contains **rule definitions** and no rule references
*   Note: filename might clash with existing old rulesets...
*   These rulesets will be the only ones listed in `ruleset.properties`. Alternatively, we could from now
    on list only the "all.xml" ruleset.

Alternative classpath location:

*   the primary category rulesets will be stored under `/rules/java/<categoryname>.xml`.
*   That way, they are **inaccessible** via `<rule ref="java-categoryname/RuleName"/>` - preventing points 3 and 4 from above.
*   There is no way, that the category filename might clash with existing old rulesets...


**Tagging Rulesets**

*   stored in classpath like now under `/rulesets/java/tags/<tagname>.xml`
*   It only contains **rule references** and no rule definitions

**Rule References**

*   By convention, we use internally only language + rule name, e.g. `<rule ref="java/JumbledIncrementer" />`, so
    that we can freely move rules around.


## Documentation Changes

The rule documentation generator should be changed in the following ways:

*   Each rule gets its own page, e.g. https://pmd.github.io/pmd/pmd_rules_java_jumbledincrementer.html
    The rule info will state: the primary category, the "tagging rulesets", snippets to include the single rule as a reference.

*   Each primary category ruleset is an index and just contains the links to the rules with the shortened description,
    e.g. https://pmd.github.io/pmd/pmd_rules_java_category_correctness.html

*   Each "tagging ruleset" gets its own page - and it again just contains the links the the rules with the shortened
    description, e.g. https://pmd.github.io/pmd/pmd_rules_java_tags_starter.html

*   Each language has an overview page, which lists the available primary categories, the "tagging rulesets",
    e.g. https://pmd.github.io/pmd/pmd_rules_java.html

## The implementation

Most challenging will be - if we use the reference id e.g. `java/JumbledIncrementer` - to find the ruleset,
in which this rule is defined. Maybe we need to load all rules (is it really that costly, that it hurts?)

It's easy, to implement a `getCategory()` method for the rules. We already have `getRuleSetName()` which returns the ruleset name of the ruleset, from which the definition of the rule has been loaded. If we decide, that the category name has nothing to do with the filename of the ruleset but the name of the ruleset, then `category == ruleset.name` holds true.

The "all.xml" ruleset might be mainained manually for the beginning, later, we
could generate it.
