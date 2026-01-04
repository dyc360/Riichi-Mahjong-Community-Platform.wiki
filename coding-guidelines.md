# MajHub 代码规范指南

本文档旨在统一 MajHub 项目的代码风格，提高代码可读性和可维护性。所有贡献者在提交代码前请务必阅读并遵守以下规范。

## 1. 通用原则

*   **DRY (Don't Repeat Yourself)**: 避免重复代码，将通用逻辑提取为函数、组件或工具类。
*   **KISS (Keep It Simple, Stupid)**: 保持代码简单，避免过度设计。
*   **SOLID**: 遵循面向对象设计的 SOLID 原则。
*   **代码清晰优于注释**: 尽量通过良好的命名和结构让代码自解释，必要时再添加注释。

---

## 2. 后端规范 (Python / Django)

### 2.1 代码风格
*   遵循 **PEP 8** 风格指南。
*   使用 **4个空格** 进行缩进，不要使用 Tab。
*   每行代码长度建议不超过 **88** 或 **120** 字符 (参考 Black/Flake8 配置)。
*   文件末尾保留一个空行。

### 2.2 命名规范
*   **变量名、函数名、方法名**: 使用 `snake_case` (例如: `get_user_profile`, `calculate_score`)。
*   **类名**: 使用 `PascalCase` (例如: `UserProfile`, `MahjongGame`)。
*   **常量**: 使用 `UPPER_CASE` (例如: `MAX_RETRY_COUNT`, `DEFAULT_TIMEOUT`)。
*   **私有成员**: 使用单下划线前缀 `_variable` 表示内部使用。

### 2.3 Django & DRF 最佳实践
*   **Models**:
    *   每个 Model 类必须包含 `__str__` 方法。
    *   字段定义中尽量使用 `help_text` 或文档字符串说明字段用途。
    *   `ForeignKey` 和 `OneToOneField` 必须指定 `related_name`，以便反向查询时语义清晰。
*   **Views**:
    *   优先使用 DRF 的 `ViewSet` 和 `GenericAPIView`，减少重复代码。
    *   业务逻辑尽量下沉到 `Services` 层或 `Model` 方法中，保持 View 层轻量 (Fat Model, Skinny View)。
*   **Serializers**:
    *   明确指定 `fields` 列表，避免使用 `fields = '__all__'` (除非确有必要)。
*   **Imports**:
    *   导入顺序: 标准库 -> 第三方库 (Django/DRF) -> 本地应用模块。
    *   推荐使用 `isort` 自动管理导入顺序。

### 2.4 类型提示 (Type Hinting)
*   鼓励在函数参数和返回值中使用 Python 类型提示，提高代码健壮性。
    ```python
    def calculate_fu(hand: List[int], win_tile: int) -> int:
        ...
    ```

---

## 3. 前端规范 (TypeScript / React)

### 3.1 代码风格
*   使用 **ESLint** 和 **Prettier** 进行代码格式化。
*   使用 **2个空格** 进行缩进。
*   语句末尾是否加分号需保持项目内统一 (建议加分号)。

### 3.2 命名规范
*   **组件文件**: 使用 `PascalCase` 命名 (例如: `UserProfile.tsx`)。
*   **组件函数**: 使用 `PascalCase` (例如: `const UserProfile = () => {}`)。
*   **变量、函数、Hooks**: 使用 `camelCase` (例如: `isLoading`, `fetchData`, `useAuth`)。
*   **接口/类型 (Interfaces/Types)**: 使用 `PascalCase`，建议不加 `I` 前缀 (例如: `User` 而不是 `IUser`)。
*   **常量**: 组件内部常量使用 `camelCase`，全局配置常量使用 `UPPER_CASE`。

### 3.3 React & TypeScript 最佳实践
*   **组件结构**:
    *   优先使用 **函数式组件 (Functional Components)** 和 **Hooks**。
    *   组件定义顺序: Imports -> Types/Interfaces -> Component -> Exports。
*   **TypeScript**:
    *   **严禁使用 `any`**，除非万不得已。遇到复杂类型请定义 `interface` 或 `type`。
    *   Props 必须定义类型。
*   **Hooks**:
    *   遵循 Hooks 规则 (只能在顶层调用)。
    *   复杂的逻辑抽取为自定义 Hooks (Custom Hooks)。
*   **State Management**:
    *   局部状态使用 `useState` / `useReducer`。
    *   全局状态根据需要选择 Context API 或其他状态管理库。

### 3.4 样式 (Tailwind CSS)
*   尽量使用 Tailwind Utility Classes，避免编写传统的 CSS 文件。
*   类名顺序建议遵循逻辑分组 (布局 -> 盒模型 -> 视觉 -> 交互)，推荐使用 `prettier-plugin-tailwindcss` 自动排序。
*   复杂的样式组合可以使用 `class-variance-authority` (CVA) 或 `clsx` / `tailwind-merge` 进行管理。

---

## 4. API 接口规范

*   遵循 **RESTful** 设计原则。
*   **URL 路径**: 使用小写字母和连字符 (kebab-case)，名词复数形式 (例如: `/api/users/`, `/api/games/{id}/play/`)。
*   **HTTP 方法**:
    *   `GET`: 获取资源
    *   `POST`: 创建资源
    *   `PUT`: 全量更新资源
    *   `PATCH`: 部分更新资源
    *   `DELETE`: 删除资源
*   **状态码**: 正确使用 HTTP 状态码 (200, 201, 400, 401, 403, 404, 500 等)。
*   **响应格式**: 统一 JSON 响应结构，包含数据和必要的元信息。

---

## 5. 注释与文档

*   **Python Docstrings**: 使用三引号 `"""` 为模块、类和函数编写文档字符串，说明功能、参数和返回值。
*   **JSDoc**: 对于复杂的 TypeScript 函数或组件，使用 `/** ... */` 编写注释。
*   **TODO 注释**: 使用 `TODO: 说明` 标记待办事项，最好附上负责人或 Issue ID。

## 6. Git 提交规范

*(详见 `git guidelines.md`)*

*   提交信息格式: `type(scope): subject`
    *   `feat`: 新功能
    *   `fix`: 修复 Bug
    *   `docs`: 文档修改
    *   `style`: 代码格式修改 (不影响逻辑)
    *   `refactor`: 代码重构
    *   `test`: 测试用例修改
    *   `chore`: 构建过程或辅助工具的变动
