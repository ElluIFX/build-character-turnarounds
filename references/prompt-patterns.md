# 多视图与迭代提示词

按任务选择模板，只填写有关字段。参考图的用途与顺序须匹配实际提供给生成工具的图像。

- [生成主设定图](#生成主设定图)
- [生成结构备选](#生成结构备选)
- [修改已采用的结构](#修改已采用的结构)
- [调整展示范围](#调整展示范围)
- [修正已发现的矛盾](#修正已发现的矛盾)

## 生成主设定图

```text
Create a reference sheet for [character and specific appearance or original design].
Purpose and focus: [intended use and the features that must be readable].
Input images in order: [original reference / adopted edit target / supporting
reference, with the relevant visible evidence for each image].

Source-confirmed features: [silhouette, proportions, colors and visible details].
User-selected changes: [adopted additions or edits, if applicable].
Shared component structure: [name, count, character-relative side, origin,
attachment, layering, and endpoint for each key component].
Use the supplied material or construction requirements: [requirements, if any].
Infer these missing areas: [minimum completion supported by the available views].
Label inferred details where the sheet needs to distinguish them from source evidence.

Views: [front, true left or right profile, back, or an additional angle with
direction and elevation]. Keep body-relative positions, scale and proportions
consistent. Use [full figure / simplified mannequin / isolated component] as needed.
Keep the key silhouette and component endpoints inside the frame.

Detail views: [component and viewing direction for each close-up].
Use the same shapes and attachment points as in the main views.
Style and layout: [target style, readable lighting, background and exact labels].
```

## 生成结构备选

先说明哪一处证据不足或冲突，再写每个候选的连接和空间关系。

```text
Shared design: [adopted proportions, silhouette, colors and components].
Unresolved structure: [missing or conflicting evidence].
Variant [identifier]: [one interpretation with its attachment and spatial relationships].
Show each interpretation in the same views and at the same scale.
Change only the parts affected by this interpretation. Label it as inferred.
```

## 修改已采用的结构

```text
Edit target: [adopted baseline image].
Modify: [named component, requested change and resulting geometry].
Preserve: [relevant proportions, body-relative positions and previous accepted changes].
Update these views and close-ups: [all views affected by the change].
Restore the existing structure in areas revealed by removing or moving a component.
Update labels affected by the change.
```

## 调整展示范围

根据目标选择要展示或遮挡的部件，必要时调整取景或增补独立视图。

```text
Edit target: [adopted design].
Presentation purpose: [intended use].
Show: [named parts and connections to make readable].
Hide in this presentation: [specific parts identified by location and attachment].
Preserve the adopted geometry, materials and styling of [parts still visible].
Adjust crop, pose or occlusion as needed to clarify the requested parts.
```

## 修正已发现的矛盾

```text
Edit target: [current sheet].
Mismatch: [observed inconsistency between specified views or details].
Correct structure: [adopted component count, shape, side and attachment].
Apply the correction in [all affected views and close-ups].
Use [one clear enlarged view / simpler layout] if the small details obscure the connection.
```
