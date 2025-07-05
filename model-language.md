Model Substitution Language (# Syntax)
繁體中文
概述
模型代換語言（Model Substitution Language, 簡稱MSL）是基於「#」操作符的形式化語法體系，用於表達和執行模型之間的代換關係。它提供了一套簡潔而強大的語法結構，支持遞歸、組合與智能操作，從而實現對任意模型的靈活轉換和計算。

核心符號

#：模型代換操作符，表示將右側模型代換進左側模型中的指定位置或結構。

括號 ()：用於明確結構分組與操作順序。

變量與常量：用於表示具體模型元素或參數。

基本語法規則

代換結構：
(模型A # 模型B) 表示將模型B代換進模型A。

遞歸代換：
代換表達式可以嵌套，如 (模型A # (模型B # 模型C))。

組合操作：
可以將多個代換組合形成複雜模型。

語義解釋：
代換結果根據模型結構和語義規則動態決定。

範例

(A # B)：將模型B代換到模型A中。

( (A # B) # C )：先將B代換入A，然後再將C代換入結果模型。

English
Overview
The Model Substitution Language (MSL) is a formal syntax system based on the # operator to express and execute substitutions between models. It provides a concise yet powerful syntactic structure supporting recursion, composition, and intelligent operations to enable flexible transformation and computation of arbitrary models.

Core Symbols

#: The substitution operator, indicating that the model on the right is substituted into a specified part or structure of the model on the left.

Parentheses (): Used to clarify structural grouping and operation order.

Variables and Constants: Represent specific model elements or parameters.

Basic Syntax Rules

Substitution Structure:
(ModelA # ModelB) means substituting ModelB into ModelA.

Recursive Substitution:
Substitution expressions can be nested, e.g. (ModelA # (ModelB # ModelC)).

Composition Operation:
Multiple substitutions can be combined to form complex models.

Semantic Interpretation:
The result of substitution is dynamically determined by the model’s structure and semantic rules.

Examples

(A # B): Substitute model B into model A.

( (A # B) # C ): First substitute B into A, then substitute C into the resulting model.